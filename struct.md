struct
====

The main purpose of the struct system is used to validate values, for lua, the values can be boolean, number, string, function, userdata, thread and table.

And in the **System** namespace, each basic data type have a **custom** struct type defined for it :

* System.Boolean - The value should be mapped to true or false, no validation, default **false**
* System.BooleanNil - The value should be mapped to true or false, no default value.
* System.RawBoolean - The value should only be true of false, default **false**
* System.String  - means the value should match : type(value) == "string"
* System.NEString - means the value must be not empty string, it'll auto trim spaces.
* System.Number  - means the value should match : type(value) == "number", default **0**
* System.NumberNil  - means the value should match : type(value) == "number" no default value
* System.Function  - means the value should match : type(value) == "function"
* System.Userdata  - means the value should match : type(value) == "userdata"
* System.Thread  - means the value should match : type(value) == "thread"
* System.Table  - means the value should match : type(value) == "table"
* System.RawTable  - means the value should match : type(value) == "table" and getmetatable(value) == nil
* System.Any - Any value

There are also some basic struct type for the System :

* System.Lambda - the lambda string like 'x,y=>x+y', please notice if the string pass the validation, it'll be converted to a function
* System.Callable - The value must be function, lambda expression or object that with __call meta-method.
* System.Class - The value must be class type.
* System.Interface - The value must be interface type.
* System.Struct - The value must be strut type.
* System.Enum - The value must be enum type.
* System.AnyType - The value must be a enum, struct, class or interface type.
* System.PositiveNumber - The positive number.
* System.NegtiveNumber - the negtive number.
* System.Integer - The integer, default 0.
* System.PositiveInteger - The positive integer.
* System.NegtiveInteger - The negtive integer.
* System.NaturalNumber - The natural number, default 0.


Those are the **basic** struct types, take the **System.Number** as an example to show how to use :

	import "System"

	-- Output : 123
	print( System.Number( 123 ) )

	-- Error : [Number] must be a number, got string.
	print( System.Number( '123' ))

All structs can be used to validate values. ( Normally, you only need to declare where and what type is needed, the validation will be done by the system, like set a value to an object's property with type settings.)

There are three struct types, member struct for common structure datas(table with special fields), array struct used to validate a group data of the same type and custom struct for other purposes.


Member Struct
----
When the value is a table, and we may expect the table contains fields with expected type values, and the **System.Table** can only be used to check whether the value is a table.

Take a position table as the example, we may expect the table has two fields : **x** - the horizontal position, **y** - the vertical position, and the fields' values should all be numbers. So, we can declare a **member** struct type like (In Lua 5.1):

	struct "Position"
		x = System.Number
		y = System.Number
	endstruct "Position"

Here, **struct** keyword is used to begin the declaration, and **endstruct** keyword is used to end the declaration. Anything defined between them will be the definition of the struct.

In Lua 5.2 and above it should be like(also works with Lua 5.1 and LuaJIT) :

	struct "Position" (function(_ENV)
		x = System.Number
		y = System.Number
	end)

The expression *x = System.Number*, the left part **x** is the member name, the right part **System.Number** is the member's type.

the type can be any classes, interfaces, enums or structs :

* For a given class, the value should be objects that created from the class.
* For a given interface, the value should be objects whose class extend from the interface.
* For a given enum, the value should be the enum value.
* For a given struct, the value should pass the validation of the struct.

So, we can test the custom struct now :

	-- Use the struct type as a validator
	pos = Position {x = 123, y = 456}

	-- Output : 123 - 456
	print(("%d - %d"):format(pos.x, pos.y))

	-- If member value is not set, the member type's default value is used
	-- y's type is System.Number, System.Number provide a default value - 0
	-- so 0 will be the value for the y
	pos = Position {x = 111}

	-- Output : 111 - 0
	print(("%d - %d"):format(pos.x, pos.y))

	-- Use the struct type as a constructor,
	-- the 'x' member is first defined, it will receive the 1st argument, so the 'y' member take the 2nd.
	pos = Position(110, 200)

	-- Output : 110 - 200
	print(("%d - %d"):format(pos.x, pos.y))


Detail about the definition
----

In the struct's definition, there is no need to use `import "System"` to import the **System** namespace, the root namespace like **System** can be accessed directly, if you want use **Number** directly, you can use `import "System"` like :

	struct "Position"
		import "System"

		x = Number
		y = Number
	endstruct "Position"

Or

	import "System"

	struct "Position"
		x = Number
		y = Number
	endstruct "Position"

The struct is the first type that defined with those special syntax, so here is an explanation :

* PLoop is designed based on controlling lua environment, so all definitions can be tracked by the PLoop system.

* The struct keyword start the declaration, and also changed the current lua environment to a private table for the struct type's definition

* The private environment can access any global features in the outside environment (mostly _G) , also has a cache system to increase performance, so normally you don't need to care how the system working.

* The private environment can access any root namespaces such like **System** directly, also can access any sub-namespaces of the namespaces that imported, so **Number** can be accessed just by import the **System**.

* There is no need to use **namespace** to give a namespace for the private environment, the private environment's namespace is the struct type itself.

* The code of the definition will be running in the private environment, so the PLoop system can track all the special defintions like `x = System.Number`, this is a simple assignment, but the value is a type, so the PLoop system know the **x** is a field of the struct.

* Except the special defintions, other definitions will be passed to do the default job, like :

		struct "Position"
			import "System"

			-- Simple lua code
			a = 123
			print(a)

			-- Special definition
			x = System.Number
			y = System.Number
		endstruct "Position"

		-- nil, a is defined in the private environment, you can't get it outside the definition
		print(a)

* endstruct is used to finished the defintion of the struct, and turn back to the original lua environment, so the **struct ... enstruct** works just like define **function ... end** to keep all code in one piece.

* The struct can be redefined any times(we'll see how to disable it in the later topic), each time a new private environment will be used to make sure the previous defintion won't affect the new one :


		struct "Position"
			import "System"

			-- Simple lua code
			x = 123

			-- Special definition
			y = Number
		endstruct "Position"

		struct "Position"
			import "System"

			-- Special definition
			x = Number
			y = Number
		endstruct "Position"

	If the redefine code using the same private environment, and **x** has a value 123, then `x = System.Number` won't be tracked by the system, so **x** won't be treated as a struct's field. Each time using a new private environment will keep the problem out the way.


Nil & `__Require__`
----

In the previous example, the **x** and **y** field can't be nil (default value is used), we can redefine it to make the field accept nil value :

	struct "Location"
		name = System.String
		x = System.Number
		y = System.Number
	endstruct "Location"

	pos = Location {x = 111}

	-- Output : nil
	print(pos.name)

The System.String doesn't provide a default value like the System.Number, so the **name** field is nil after the validation. 

Normally, the enum type and struct type may provide a default value, and the user know how to use them, there is no need to require the field can't be nil.

But if your really want people put some value in it, you can use an attribute `System.__Require__` to declare the field can't be nil :

	import "System"

	struct "Location"
		__Require__() name = String
		x = Number
		y = Number
	endstruct "Location"

	-- Error : Usage : Location(name, x, y) - name can't be nil.
	pos = Location {x = 111}


Default field value
----

If you want set default values for the fields and don't want use the type's default value, we can use `System.__Default__` attribute to set default value for fields :

	struct "Position"
		import "System"

		__Default__( 1 )
		x = System.Number

		__Default__( 2 )
		y = System.Number
	endstruct "Position"

	pos = Position()

	-- Output : 1 - 2
	print(("%d - %d"):format(pos.x, pos.y))


Validator & Initializer
----

Besides the member's type validation, the author can also provide a custom validator, a function defined with the struct's name should be treated as the struct's validator.

Take a struct with two members : **min**, **max**, the **min** value can't be greater than the **max** value, so we should write :

	struct "MinMax"
		min = System.Number
		max = System.Number

		function MinMax(value)
			assert(value.min <= value.max, "%s.min can't be greater than %s.max.")
		end
	endstruct "MinMax"

	-- Error : Usage : MinMax(min, max) - min can't be greater than max.
	minmax = MinMax(200, 100)


The validator will receive the struct object as its argument to do the validation. In the error message, there are two "%s." used to represent the value, and will be replaced by the validation system considered by where it's using. Here an example to show :

	struct "Value"
		value = System.Number
		minmax = MinMax
	endstruct "Value"

	-- Error : Usage : Value(value, minmax) - minmax.min can't be greater than minmax.max.
	v = Value(100, {min = 200, max = 100})

So, you can quickly find where the error happened.

Remember, when a value is passed to the validator, it has already passed the type checking, so no need to check it again in your validator.

The validator can only be used to validate the value, not to change it(when the value is a table, the system can't block you to modify the value, but it's better to avoid it). When you need to modify the value, you should apply an Initializer to the struct :

	struct "Pos"
		x = Number
		y = Number

		function __init(value)
			value.r = math.sqrt(value.x^2 + value.y^2)
		end
	endstruct "Pos"

	-- 5
	print(Pos(3, 4).r)

If a method named `__init` is defined, it would be used as the struct's Initializer, the Initializer should be called when the validation is finished.

Before the r160 version, the validator'll do the Initializer's job, but in the overload system, to make sure the arguments won't be changed by struct validation, the system need clone the arguments to do the validation, that's a huge cost. So since the r160 version, the validator'll only do the validation, the modification can only be done in the Initializer.


Other Definition Format For Member Struct
----
You can also define the member struct with a table definition like :

        struct "Person" {
            -- Define the with order, if using name = { type = String}, 
            -- the system can't figure out the order of members
            { name = "name", type = System.String, require = true },
            { name = "age", type = System.Number, default = 0 },

            -- Validator (no key or key is the struct's name)
            function (p)
                assert(p.age > 0, "%s.age must be greater than 0")
            end,

            -- Initializer
            __init = function(p)
                p.age = math.floor(p.age)
            end,
        }

        -- Usage : Person(name, age) - age must be greater than 0
        o = Person("Ann", -3)

Array Struct
----

When we want to validate numeric index table container several values of the same type :

	a = {"Hello", "This", "is", "a", "index", "table"}

We can declare an **array** struct for those types with a simple table definition:

        import "System"

        struct "StringTable" { System.String }

        -- Error : Usage : StringTable(...) - [3] must be a string, got number.
        a = StringTable{"Hello", "World", 123}

There is also some other formats to define the array struct for history reason, but you should use this format since it's the simplest.


Custom Struct
----

Custom struct are data types like number, string and etc that can't be done with member and array struct.

So if we want created an numeric type for positive integer, we can do it like :

	import "System"

	__Default__( 1 )
	struct "PositiveInteger"
		function PositiveInteger(value)
			assert(type(value) == "number", "%s must be a number, got " .. type(value))
			assert(value >= 1, "%s must be no less than 1")
			assert(math.floor(value) == value, "%s must be integer")
		end
	endstruct "PositiveInteger"

	-- Error : [PositiveInteger] must be integer
	o = PositiveInteger(1.3)

	-- Using the PositiveInteger type
	struct "Pos"
		x = PositiveInteger
		y = PositiveInteger
	endstruct "Pos"

	-- So default value is used
	p = Pos()

	-- Output : 1	1
	print(p.x, p.y)


Like field in member struct definition, `__Default__` can be used to set default value for the data type, only custom struct can have a default value.

BTW. `__Default__` can also be used on an enum type to give it a default value.

If the Initializer return a value, the value would be used as the final value, or the original value would be used :

	struct "UniqueObj"
		unique = newproxy()

		function __init(value)
			return unique
		end
	endstruct "UniqueObj"

	-- Output : userdata: 0x7fafe370a268
	print(UniqueObj(1))

	-- Output : userdata: 0x7fafe370a268
	print(UniqueObj(2))

For the **System.Boolean** data type, no matter what value is passed in, only true/false will be return back.

You can also define the custom type with table definition, just don't set any member or type in it(only the Validator and Initializer):

        struct "PNumber" {
            -- Validator
            function (val)
                assert(type(val) == "number", "%s must be a number, got " .. type(val))
                assert(val >= 1, "%s must be no less than 1")
            end
        }

        -- [PNumber] must be no less than 1
        v = PNumber(-1)


A complex example
----

Now, let's defined a special struct type :

	struct "Person"
		import "System"

		struct "Children" { Person }

		__Default__ "male"
		enum "Gender" {
			"male",
			"female",
		}

		name = String
		gender = Gender
		father = Person
		mother = Person
		children = Children

		-- generate the relationship
		function __init(self)
			if self.children then
				for _, child in ipairs(self.children) do
					if self.gender == Gender.Male then
						child.father = self
					else
						child.mother = self
					end
				end
			end
		end

	endstruct "Person"

The **Person** struct is a **member** struct type, it contains an enum type named **Gender**, like I said, the private environment is using the struct type as the namespace, so the enum can be accessed like **Person.Gender**.

Also an **array** struct type is defined in it with name **Children**, specially, it using **Person** as its element's type, when using `struct "Person"`, the **Person** struct type is created and can be used, no matter its definition is finished or not.

The **Person** struct need a **name** field to store its name, **gender** to store its gender, and three optional field to store the relationship between the person objects.

Also an Initializer is added to generate the relationship for person objects, here is the test :

	king = Person {
		name = "King",
		gender = "male",
		children = {
			Person {
				name = "Ann",
				gender = "female",
				children = {
					Person ("Kite", "female"),
				},
			},
		}
	}

	kite = king.children[1].children[1]

	-- Output : King
	print(kite.mother.father.name)

Here the Initializer is used to build the relationships.


Struct Member Method
----

The last part about the struct is the struct methods. Any functions that defined in the struct definition, if the name is not the struct's name and not the `__init`, will be treated as the struct methods, and those methods will be copyed to the data when created or validated, and won't work for custom strut data.

Now we give the **Person** struct type a new method to add child :

	struct "Person"
		import "System"

		struct "Children" { Person }

		__Default__ "male"
		enum "Gender" {
			"male",
			"female",
		}

		name = String
		gender = Gender
		father = Person
		mother = Person
		children = Children

		-- generate the relationship
		function __init(self)
			if self.children then
				for _, child in ipairs(self.children) do
					if self.gender == Gender.Male then
						child.father = self
					else
						child.mother = self
					end
				end
			end
		end

		-- Add Child
		function AddChild(self, child)
			-- don't forget validate the child
			child = Person( child )

			self.children = self.children or {}

			table.insert(self.children, child)

			if self.gender == Gender.Male then
				child.father = self
			else
				child.mother = self
			end
		end

	endstruct "Person"

	king = Person("King", "male")
	kite = Person("Kite", "female")

	king:AddChild(kite)

	-- King
	print(kite.father.name)

	-- function: 00865FE0
	print( rawget(kite, "AddChild") )


So, the methods are just copied to the datas.It's useful when you don't need some inheritance features.

Those datas are just normal lua tables without metatable settings, so, the struct system is just used to help you created complex structure tables with a specific manner.


Struct Static Method
----

We also can define static method for the struct, those methods can only be accessed by the struct itself, and won't be copied to its data tables.


	import "System"

	struct "Person"
		-- Member
		name = String

		-- Method
		person_Count = 0

		__Static__() function GetCount()
			return person_Count
		end

		-- Initializer
		function __init(self)
			person_Count = person_Count + 1
		end
	endstruct "Person"

	o = Person("King")
	o = Person("Ann")

	-- Output : nil
	print(o.GetCount)

	-- Output : 2
	print(Person.GetCount())

Here, we use an attribute `__Static__` to describe the method is a static method of the struct. We'll see how the attribute can be used in class & interface.

**Attributes** are classes, `__Static__()` is used to create an object before the method definition, this'll mark the method is a static one.


New member definition
====

From r137, a new definition format for struct member is supported.


		import "System"

		struct "Person"
			member "Name" { Type = String, Require = true }
			member "Age" { Type = Number, Default = 1 }
		endstruct "Person"

		o = Person("Ann")

		-- 1
		print(o.Age)

		-- Error : Usage : Person(Name, Age) - Name can't be nil.
		o = Person()

Using *member* to start the member definition, in the information table, _Type_ means the value's type, _Require_ means whether the member is required and can't be nil, _Default_ means it's default value.

If using _Require_ and _Default_ together, the _Default_ would be ignored. You can also use _type_, _require_, _default_ for it, case ignored.


`__Base__` attribute and struct's inheritance
----

A struct can inherit another struct type with `System.__Base__` attribute, the struct type must be the same to the inherited one.

* Member struct : Inherit the member and non-static methods, also the base struct's validator and initializer will be used before the struct's validator and initializer.
* Array struct : Inherit the array element and non-static methods, the struct can declare new array element based on the base struct's array element, also the base struct's validator and initializer will be used before the struct's validator and initializer.
    * If the base struct's element type is interface, the struct's element type must be interface or class that (extend)inherit it.
    * If the base struct's element type is class, the struct's element type must be class that inherit it.
    * If the base struct's element type is struct, the struct's element type must be struct that use it as base struct.
* Custom struct : The base struct's validator and initializer will be used before the struct's validator and initializer.

Take Number structs as an example :

	__Base__(Number) __Default__(0)
	struct "Integer"{ function(val) assert(floor(val) == val, "%s must be an integer.") end }

	__Base__(Integer) __Default__(0)
	struct "NaturalNumber"  { function(val) assert(val >= 0, "%s must be natural number.") end }

Here we define the Integer based on the Number, and the NaturalNumber based on the Integer. Here is a test :

	-- [NaturalNumber] must be a number, got string.
	v = NaturalNumber("hi")

	-- [NaturalNumber] must be an integer.
	v = NaturalNumber(1.3)

	-- [NaturalNumber] must be an integer.
	v = NaturalNumber(-1)

Another example for member struct :

	struct "P" { x = Number }

	__Base__(P)
	struct "R" { y = Number }

	__Base__(R)
	struct "Q" { z = Number }

	-- x:1, y:2, z:3
	o = Q(1, 2, 3)