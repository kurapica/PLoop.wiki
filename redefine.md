Redefine features
====

Those class, enum, struct and interface features are all re-definable if they are not sealed, here are the rules :

* If feature defined with `System.__Sealed__` attribute, it's sealed and can't be re-defined.

* Only features defined in the same namespace or the same private environment can be re-defined, so, if there is a class **System.Widget.Frame**, in your program, you import "System.Widget", and define a new class **Frame**, it won't re-define the **System.Widget.Frame**, but if you declare your program in **System.Widget** namespace, you can re-define it.

* For Enum : re-define enums **would** clear all settings.

		enum "EnumType" {
			"First",
			"Second",
			"Third",
		}

		-- Output : Third
		print(EnumType.Third)

		enum "EnumType" {
			"First",
			"Second",
		}

		-- Output : Third is not an enumeration value of EnumType.
		print(EnumType.Third)

* For Struct : re-define struct **would** clear all settings.

		struct "Position"
			x = System.Number
			y = System.Number
			z = System.Number
		endstruct "Position"

		struct "Position"
			x = System.Number
			y = System.Number
		endstruct "Position"

		p = Position(1, 2, 3)

		-- Output : 1	2	nil
		print(p.x, p.y, p.z)

* For Class : re-define class **wouldn't** clear previous settings, it works like partial class. Object would receive new features. If you want add new method to it, just set the new method to the class is okay.

		class "ClsA"
			property "Name" { Type = System.String }
		endclass "ClsA"

		o = ClsA{ Name = "Oliva" }

		-- Redefine the class
		class "ClsA"
			function Hi(self)
				print("Hi, " .. self.Name)
			end
		endclass "ClsA"

		-- Output : Hi, Oliva
		o:Hi()

		-- Give the class a new method
		ClsA.Walk = function(self)
			print(self.Name .. " is walking")
		end

		-- Output : Oliva is walking
		o:Walk()


* For Interface : re-define interface **wouldn't** clear previous settings. Object would receive new features. If you want add new method to it, just set the new method to the interface is okay.

		-- Follow previous example
		interface "IFAge"
			property "Age" { Type = System.Number }
		endinterface "IFAge"

		class "ClsA"
			extend "IFAge"
		endclass "ClsA"

		-- Error : Age must be a number, got string.
		o.Age = "test"

		-- Give a new method to the interface
		IFAge.HowOld = function(self)
			print(self.Name .. " is " .. self.Age .. " older.")
		end

		o.Age = 123

		-- Output : Oliva is 123 older.
		o:HowOld()


Redefine features by using assignment
====

You also can redefine types by simple assignment.

 		class "ClsB" {}

		-- Property
		ClsB.Name = System.String
		ClsB.Age = { Type = System.Number, Default = 1 }

		-- Method
		function ClsB:Intro()
				print(("My name is %s, I'm %d old"):format(self.Name, self.Age))
		end

		-- Example
		ob = ClsB{ Name = "Ann", Age = 14 }

		-- My name is Ann, I'm 14 old
		ob:Intro()


Here is the rules :

* If the data type is sealed, you can only add features to it, changing features are not allowed.

		import "System"

		__Sealed__()
 		class "ClsC" {}

 		ClsC.Name = String

 		-- Error : ClsC.Name is sealed, can't be overridden.
 		ClsC.Name = Number

* For **struct** :
    * If the key is number or can be converted to number or the name of the struct and the value is a function, the value would be the struct's validator.
    * If the key is number or can be converted to number, if the value is a type, the struct would be converted to a array struct and the element's type is set by the value, if the value is a table, the table would be used as member information if it contains _name_ field, any other value would be used as the custom struct's default value.
    * If the key is string and can't be converted to number, if the value is function it would be used as the struct's methods(can use `System.__Static__` to mark it as static method), if the value is a table or type, it would be used as the member struct's memeber.

			struct "Pos" {}
			Pos.x = { Type = Number, Require = true }
			Pos.y = { Type = Number, Require = true }
			Pos.Pos = function(value)
				value.r = math.sqrt(value.x ^ 2 + value.y ^2)
			end

			-- 5
			print( Pos(3, 4).r )

			-- false   Usage : Pos(x, y) - x can't be nil.
			print( pcall ( Pos ))

			struct "Length" {}
			Length[1] = 0

			struct "Record" {}
			Record.Name = String
			Record.Length = Length

			-- 0
			print(Record().Length)


* For **interface** and **class**, only string key can be accepted :
    * If the string key is the class's static property, the system would try to assign it to the property.
    * If the value is a data type like enum, struct, class or interface, it would be treated as property definition.
    * If the value is a table, it would be treated as property definition.
    * If the value is a function, if the key is the name of the type, the function would be used as constructor or initializer.
    * If the value is true, the key would be treated as an event of the type.
    * Otherwise, error would be thrown out.

Using table to define types are very simple, but that's hard to using attribute on it's features like methods.By using the assignment, it won't be a problem now.


	import "System"

	class "Person" {
		Name = String,
		Age = Number,
	}

	__Arguments__{ Person }
	function Person:Greet(per)
		print( ("Hi %s, my name's %s."):format(per.Name, self.Name) )
	end

	__Arguments__{ String }
	function Person:Greet(name)
		print( ("Hi %s, my name's %s."):format(name, self.Name) )
	end

We give the Person class an override method - Greet :

	per = Person{ Name = "Ann" }

	-- Hi King, my name's Ann.
	per:Greet( Person{ Name = "King"} )

	-- Hi Jane, my name's Ann.
	per:Greet( "Jane" )

The overload system can be used with the assignment.


Super & This
====

When define a class's constructor, you can use _Super_ and _This_ to call the super class or other constructor to do the jobs. But _Super and _This_ can only be used in the class's definition environment, so when you define class with table and assignment, you can't use _Super_ and _This_.

So if you have a class *A*, you can use *A.Super* and *A.This* to get it done :


			import "System"

			class "A" {}

			function A:A(...)
				print("[A]", ...)
			end

			class "B" { A }

			__Arguments__{ String }
			function B:B(name)
				B.Super(self, "Name", name)
			end

			__Arguments__{ Number }
			function B:B(age)
				B.Super(self, "Age", age)
			end

			__Arguments__{ String, Number }
			function B:B(name, age)
				B.This(self, name)
				B.This(self, age)
			end

			-- [A]	Name	Ann
			-- [A]	Age	12
			o = B("Ann", 12)
