Redefine features
====

For now, we introduced the namespace, enum, struct, class and interface. Let's dig deep to get some more details.

The first thing is about the type's redefinition.

* Only features defined in the same namespace or the same private environment can be redefined, so, if there is a class **System.Widget.Frame**, in your program, you import "System.Widget", and define a new class **Frame**, it won't redefine the **System.Widget.Frame**, but if you declare your program in **System.Widget** namespace, you can redefine it.

* For Enum : redefine enums would clear all settings.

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

* For Struct : redefine struct would clear all settings.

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

* For Class : redefine class wouldn't clear previous settings. Object would receive new features. If you want add new method to it, just set the new method to the class is okay.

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


＊ For Interface : redefine interface wouldn't clear previous settings. Object would receive new features. If you want add new method to it, just set the new method to the interface is okay.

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
