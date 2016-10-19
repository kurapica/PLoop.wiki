Serialization
====

Take an example :


		require "PLoop_Web"

		import "System.Serialization"
		import "System.Web"

		json = [==[
		{
			"debug": "on\toff",
			"nums" : [1,7,89,4,5,6,9,3,2,1,1,9,3,0,11]
		}]==]

		data = System.Serialization.Deserialize(JsonFormatProvider(), json)

		-- {debug="on\9off",nums={[1]=1,[2]=7,[3]=89,[4]=4,[5]=5,[6]=6,[7]=9,[8]=3,[9]=2,[10]=1,[11]=1,[12]=9,[13]=3,[14]=0,[15]=11}}
		print(System.Serialization.Serialize(StringFormatProvider(), data))


The example is using *System.Serialization* deserialize a json string to lua data by using *System.Web.JsonFormatProvider*, then use *System.Serialization.StringFormatProvider* to serialize the data to a string.

*System.Serialization.Deserialize* and *System.Serialization.Serialize* are static methods.

The *System.Serialization.Deserialize* would convert ploop type data into normal lua data, then passed the lua data to a format provider, the provider would translate the lua data to the target format data.

The *System.Serialization.Serialize* would use the format provider to translate the target format data into lua data, if a ploop type is provided or contained in the lua data, the lua data would be converted to the type data. 

So :

* Deserialize : PLoop object -> lua table -> target format( string, json, xml )
* Serialize : target format -> lua table -> PLoop object

The *JsonFormatProvider* is defined in *System.Web* that defined in [PLoop_Web](https://github.com/kurapica/PLoop_Web). The *StringFormatProvider* is defined in *System.Serialization*.


Serializable Type
====

Not all ploop type data are serializable, the enum are always serializable, a serializable class or serializable custom struct must have the attribute `System.Serialization.__Serializable__`. The array struct is serializable only if it's element type is serializable, the member struct is serializable only if all the members' type is serializable(unless the member is marked as non-serialized).

You can also use `System.Serialization.__NonSerialized__` to mark class's property or struct's member as non-serialized data.

For examples, we'll only use string as the target format, so only *StringFormatProvider* would be used. So take an example :


		import "System"
		import "System.Serialization"

		namespace "Test"

		__Serializable__()
		class "Person" {
			Name = String,
			Age = Number,
			Childs = struct { Person }
		}

		King = Person {
			Name = "King", Age = 65,
			Childs = {
				Person {
					Name = "Ann", Age = 33,
					Childs = {
						Person { Name = "Dio", Age = 12 }
					}
				}
			}
		}

		print( Serialization.Serialize( StringFormatProvider{ Indent = true }, King ) )

The result would be


		{
			__PLoop_ObjectType = "Test.Person",
			Childs = {
				[1] = {
					__PLoop_ObjectType = "Test.Person",
					Childs = {
						[1] = {
							__PLoop_ObjectType = "Test.Person",
							Age = 12,
							Name = "Dio"
						}
					},
					Age = 33,
					Name = "Ann"
				}
			},
			Age = 65,
			Name = "King"
		}

StringFormatProvider has several properties :

* Indent - Whether using indented format, default false
* LineBreak - The line break, default '\n'
* IndentChar - The char used as the indented character, default '\t'
* ObjectTypeIgnored - Whether ignore the object's type for serialization, default false

Since we turn *Indent* on, the result would be format, we would see there were several "__PLoop_ObjectType", if the object's type is defined in a namespace, it would be stored in the string, so when we deserialize the string, we'll know what type the data would be, if we turn on the *ObjectTypeIgnored*, the "__PLoop_ObjectType" won't be output.

Now, we'll try to deserialize the string :

		import "System"
		import "System.Serialization"

		namespace "Test"

		__Serializable__()
		class "Person" {
			Name = String,
			Age = Number,
			Childs = struct { Person }
		}

		King = Person {
			Name = "King", Age = 65,
			Childs = {
				Person {
					Name = "Ann", Age = 33,
					Childs = {
						Person { Name = "Dio", Age = 12 }
					}
				}
			}
		}

		data = Serialization.Serialize( StringFormatProvider{ Indent = true }, King )

		p = Serialization.Deserialize( StringFormatProvider(), data)

		-- Test.Person	Dio
		print( getmetatable(p), p.Childs[1].Childs[1].Name)

So the p is *Person* type data, and we get all data back. Now, if we turn on the ObjectTypeIgnored :


		data = Serialization.Serialize( StringFormatProvider{ ObjectTypeIgnored  = true }, King )

		p = Serialization.Deserialize( StringFormatProvider(), data)

		-- nil	Dio
		print( getmetatable(p), p.Childs[1].Childs[1].Name)

The p has no type related, since the system won't know what type it would be. We should provide the type like :

		data = Serialization.Serialize( StringFormatProvider{ ObjectTypeIgnored  = true }, King )

		p = Serialization.Deserialize( StringFormatProvider(), data, Person)

		-- Test.Person	Dio
		print( getmetatable(p), p.Childs[1].Childs[1].Name)


Normally, we should provide the type in both *Serialize* and *Deserialize*, but since the King is a *Person* object, the system can easily know how to handle it, so we can ignored it.

But when we using the system on struct, we must provide the type in the *Serialize*, (whether using in *Deserialize* depends on whether using ObjectTypeIgnored or not).

		import "System"
		import "System.Serialization"

		namespace "Test"

		struct "Person" {
			Name = String,
			Age = Number,
			Childs = struct { Person }
		}

		King = Person {
			Name = "King", Age = 65,
			Childs = {
				Person {
					Name = "Ann", Age = 33,
					Childs = {
						Person { Name = "Dio", Age = 12 }
					}
				}
			}
		}

		data = Serialization.Serialize( StringFormatProvider(), King, Person )

		p = Serialization.Deserialize( StringFormatProvider(), data)


So why provide the struct type on a normal lua data(struct is just normal lua data), the reason is, the type would be passed to the format provider, if the provider know the data is a array struct, it wouldn't check all the data to know it( special for json data format).

There are more reasons to pass type to the *Serialize* and *Deserialize*.


Custom Serialize & Deserialize
====

Not all the class data are so simple, in some condition, the system can't figure out the true data that need to be serialized(The system can only handle the class's properties not super class's), or the classes have constructor defined(not support the init-table), the system won't know how to create the object.

So, the type should provide the information by itself.

A class need to do custom serialization must extend the `System.Serialization.ISerializable` interface, the interface defined a method *Serialize*, it receive one argument `System.Serialization.SerializationInfo`, the class have two methods:

* obj:SetValue(name, value, valueType)  -- Store the data to the SerializationInfo.
* obj:GetValue(name, valueType)         -- Get the data from the SerializationInfo with data type.

So the class object can save the data to the SerializationInfo object, and then the system can use the SerializationInfo for serialization.

The class also should have an overloaded constructor that only accept the SerializationInfo as argument. Here is an example :

		import "System"
		import "System.Serialization"

		namespace "Test"

		__Serializable__()
		class "Person" (function (_ENV)
			extend "ISerializable"

			property "Name" { Type = String }
			property "Age" { Type = Number }

			function Serialize(self, info)
				info:SetValue("name", self.Name, String)
				info:SetValue("age", self.Age, Number)
			end

			__Arguments__{ String, Number }
			function Person(self, name, age)
				self.Name = name
				self.Age = age
			end

			__Arguments__{ SerializationInfo }
			function Person(self, info)
				This(self, info:GetValue("name", String) or "Noname", info:GetValue("age", Number) or 0)
			end
		end)

		__Serializable__()
		class "Student"(function (_ENV)
			inherit "Person"

			property "Score" { Type = Number }

			function Serialize(self, info)
				info:SetValue("score", self.Score, Number)

				-- Call the Super's Serialize
				Super.Serialize(self, info)
			end

			__Arguments__{ SerializationInfo }
			function Student(self, info)
				Super(self, info)

				self.Score = info:GetValue("score", Number)
			end
		end)

		Ann = Student("Ann", 16)
		Ann.Score = 81

		data = Serialization.Serialize( StringFormatProvider(), Ann)

		-- {__PLoop_ObjectType="Test.Student",name="Ann",age=16,score=81}
		print(data)

		p = Serialization.Deserialize( StringFormatProvider(), data)

		-- Test.Student	Ann	16	81
		print( getmetatable(p), p.Name, p.Age, p.Score)