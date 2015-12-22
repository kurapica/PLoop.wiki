Overload
====

Overload means we can define many methods with same name and different arguments, the system works for methods(class, struct and interface), constructors(class) and meta-methods(class).

Lua didn't support overload, and we can't get argument informations from a lua function. An attribute is added to solve the problem - `System.__Arguments__`.

Take an example :

	class "Person"

		import "System"

		property "Name" { Type = String, Default = "Anonymous" }
		property "Age" { Type = Number, Default = 0 }

		__Arguments__{ Number } -- Only set age
		function SetInfo(self, age)
			-- Call the SetInfo method directly
			return SetInfo(self, "Anonymous", age)
		end

		__Arguments__{ String }  -- Only set name
		function SetInfo(self, name)
			-- Call SetInfo as object method, works same
			return self:SetInfo(name, 0)
		end

		__Arguments__{ String, Number }  -- Set both name & age
		function SetInfo(self, name, age)
			self.Name = name
			self.Age = age

			-- display informations
			print(("[Person]%s (%d)"):format(self.Name, self.Age))
		end

		__Arguments__{  }  -- Receive nothing
		function SetInfo(self)
			return SetInfo(self, "Anonymous", 0)
		end

	endclass "Person"

	o = Person()

	-- Output : [Person]Oliva (0)
	o:SetInfo("Oliva")

	-- Output : [Person]Anonymous (23)
	o:SetInfo(23)

	-- Output : [Person]Ann (32)
	o:SetInfo("Ann", 32)

	-- Output : [Person]Anonymous (0)
	o:SetInfo()

	-- Error :
	-- Usage : Person:SetInfo(  )
	-- Usage : Person:SetInfo( System.String, System.Number )
	-- Usage : Person:SetInfo( System.String )
	-- Usage : Person:SetInfo( System.Number )
	o:SetInfo(true)


We can see, the **Person** class has two properties, and **"one"** methods. The **SetInfo** method has 4 function definition with different __Arguments__ settings. 

So, `__Arguments__{ String, Number }` means the function only receive two arguments, first is string, and the second is a number.  And the `__Arguments__{  }` means the function will receive nothing. When call the object method, one definition that match the input arguments will be chosen , if not exist, an error would be raised to show the usages.

Normally, it's not encouraged to use the override system in lua coding. You can check the arguments in function definition by yourself. Only If your method won't be called frequently, you can use the overload system to avoid validation coding.

_WARNING_ : Don't use overload method and normal method with same name in one class|interface|struct, it'll overwrite the previous one. If you want receive all, you can define method with `__Arguments__{ Argument( System.Any, true, nil, nil, true) }`. But when your class's overload methods don't match the arguments, the overload system would try to use the same name methods that defined in it's super class or extended interfaces.


		import "System"

		class "A" { }

		__Arguments__{ String }
		function A:SetInfo(name)
			print("Set Name ", name)
		end

		class "B" { A }

		__Arguments__{ Number }
		function A:SetInfo(age)
			print("Set Age ", age)
		end

		o = B()

		-- Set Name 	Ann
		o:SetInfo("Ann")

		-- Set Age 	12
		o:SetInfo(12)



Init Table & Class Constructor
----

In the [[Class|class]] part, the init table is used to help creating objects. But the init table mechanism  can't work when your class have a constructor, because the constructor can receive arguments to do the init jobs for the created object, the system won't know whether the table is used by the constructor or be used as the init table.

If you still need the init table works for your class, you must let the system know the init table mechanism can still work. There are three rule to achieve this :

* The class can't have a constructor that without `__Arguments__`
* The class can't have a constructor with `__Arguments__` settings that can handle the init table like `__Arguments__{ Table }` .
* The class must have one constructor with `__Arguments__{ }`, that should make the system know your class is prepared to receive the init table, the 0-args constructor will be called before the init table is used, you can use it to do some init job like binding some stackable event handlers.

So, here is an example :

	class "PersonWithInit"
		import "System"

		event "OnPropChanged"

		property "Name" { Type = String , Event = "OnPropChanged" }
		property "Age" { Type = Number, Event = "OnPropChanged" }

		local function OnPropChanged(self, new, old, prop)
			print(("[%s] %s -> %s"):format(prop, tostring(old), tostring(new)))
		end

		__Arguments__{ String, Number }
		function PersonWithInit(self, name, age)
			self.Name = name
			self.Age = age

			-- Like using 'Super' call super class's constructor
			-- Using 'This' can call other constructor of the class with different arguments
			This(self)
		end

		__Arguments__{ }
		function PersonWithInit(self)
			self.OnPropChanged = self.OnPropChanged + OnPropChanged
		end
	endclass "PersonWithInit"

	-- Output : Nothing
	Jury = PersonWithInit( "Jury", 21 )

	-- Output : [Name] Jury -> Julian
	Jury.Name = "Julian"

	-- Output (The init table works after the constructor is called ) :
	-- [Name]  -> Ann
	-- [Age] 0 -> 23
	Ann = PersonWithInit{ Name = "Ann", Age = 23 }

	-- Output : [Age] 23 -> 24
	Ann.Age = Ann.Age + 1

If you want call other constructor in one constructor, you should use **This** to call the class's other constructor, or using **Super** to call the super class's constructor, just make sure you won't step into an endless loop. 


__Arguments__ & Argument
----

When create a `__Arguments__` attribute, we should apply a list of argument settings, an argument setting is a struct object, the strut is defined like :

	struct "Argument"
		Type = AnyType
		Nilable = Boolean
		Default = Any
		Name = String
		IsList = Boolean
	endstruct "Argument"

* **Type** - The arg value't type like `System.Number`.
* **Nilable** - true if the arg is optinal, if one arg is optional, the args behind it must be optional.
* **Default** - The arg's default value, just for the optional arg.
* **Name** - The arg's name
* **IsList** - Can only be set to true on the last arg, `__Arguments__{ Number, { Type = String, IsList = true } }` means the function can receive many args, the first arg should be number, and else should be string, if the arg is optional, there can be 0 to many parameters, if the arg isn't optional, there must be at least 1 parameter for it.

If you only want specified the **Type**, you don't need write down the whole strut object, just the **Type** value is okay, so we can use `__Arguments__ { Number, String }` instead of `__Arguments__ { { Type = Number }, { Type = String } } `.

If you apply the whole struct object, the error message of the usage would be more complete:

	class "TestPerson"
		import "System"

		__Arguments__	{ 
					{ Name = "name", Type = String , Default = "Anonymous" },
					{ Name = "age", Type = Number, Nilable = true, Default = 0 }, 
				}
		function SetInfo(self, name, age)
			-- body
		end

	endclass "TestPerson"

	o = TestPerson()

	-- Error : Usage : TestPerson:SetInfo( name As System.String, [age As System.Number = 0] )
	o:SetInfo()

The **Default** value is useless if the **Type** value can't be nil.

Also, you can use `Argument(String, true, "Noname", "name")` instead of `{ Name = "name", Type = String , Default = "Noname", Nilable = true }`. It would be more easy to use since you don't need to remember the fields.


Required & Optional & Listable Arguments
----

Three are three types of the arguments :

* Required - The **Nilable** is false or nil, the argument require a value of the type.
* Optional - The **Nilable** is true, the **Default** value(can be nil) would be used if no value passed in.
* Listable - The **IsList** is true, the values passed in could be a list of the **Type**, if the **Type** is defined without **Nilable**, there must be at least one value of the **Type**.

Take an example :

	-- The function can only be called like obj:SetInfo(1, "12")
	__Arguments__{ Number, String }
	function SetInfo(self, name, age)
	end

	-- The function can be called like obj:SetInfo(123) == obj:SetInfo(123, "Noname")
	__Arguments__{ Number, { Type = String, Nilable = true, Default = "Noname" }}
	function SetInfo(self, age, name) end

	-- The function can receive any object of Person class(at least 1)
	-- Like obj:SetChildren( Person("A"), Person("B"))
	__Arguments__{ { Type = Person, IsList = true } }
	function SetChildren(self, ...) end

	-- So the funciton is used to set name & age & chidlren in one method
	-- It can be called like obj:SetInfo(12, "Ann", Person("A"), Person("B"))
	-- Since the Listable argument can be nil, also obj:SetInfo(12, "Ann")
	__Arguments__{ Number, String, { Type = Person, Nilable = true, IsList = true} }
	function SetInfo(self, age, name, ...) end

	-- You can't use list arg behind the optional arg, since the system can't check who is who
	-- Error : Usage : __Arguments__{ arg1[, arg2[, ...] ] } : arg3 can't be a list
	__Arguments__{ Number, Argument(String, true), { Type = Person, Nilable = true, IsList = true} }
	function SetInfo(self, age, name, ...) end

You can see how to use those arguments, there are also some rules :

* Only **Optional** argument can be defined after **Optional** argument.
* *Listable* argument can't be defined after **Optional** argument.So the last example failed.