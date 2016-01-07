Normal Syntax
====

First is the syntax to define enum, struct, interface, class in Lua 5.1 :

	require "PLoop"

	-- Define enum
	enum "Result" {
		"East",
		"South",
		"West",
		"North",
	}

	-- Define struct
	struct "MinMax"
		-- Define Members
		min = System.Number
		max = System.Number

		-- Define Validator
		function MinMax(self)
			assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
		end
	endstruct "MinMax"

	-- Define interface
	interface "IFPerson"
		-- Define event
		event "OnPropertyChanged"

		-- Define property
		property "Name" { Type = System.String, Event = "OnPropertyChanged" }
		property "AGe" { Type = System.Number, Event = "OnPropertyChanged" }

		-- Define method
		function Greet(self, target)
			print(("Hello %s, I'm %s."):format(target.Name, self.Name))
		end

		-- Define Initializer
		function IFPerson(self)
			print("Person Added : " .. self.Name)
		end
	endinterface "IFPerson"

	-- Define class
	class "Student"
		inherit "System.Object"
		extend "IFPerson"

		-- Define event
		event "OnScoreChanged"

		-- Define property
		property Score { Type = System.Number, Event = "OnScoreChanged" }

		-- Define method
		function CheckScore(self)
			if self.Score >= 60 then
				print(self.Name .. " Pass")
			else
				print(self.Name .. " Fail")
			end
		end

		-- Define Constructor
		function Student(self)
			self.OnScoreChanged = self.OnScoreChanged + print
		end
	endclass "Student"

The syntax that define the enum is so simple, so there are no other definition formats for it. 

For the struct, interface & class, their definition is controlled by using lua environment. It's started from one keyword : struct | interface | class, stop by another keyword : endstruct | endinterface | endclass.

There are few disadvantages :

* No closure allowed, when you define them in a function, the definition environment can't access the local variables that defined in the function, so no closure is allowed.
* In Lua 5.2, the environment is controlled by `_ENV`, if there is no debug lib, `getfenv` and `setfenv` can't be created, the normal syntax can't be used.
* In some custom lua environment, there are no `getfenv` and `setfenv`, the normal syntax also can't be used.

So, PLoop also provides other definition syntax.


Function As Definition
====

It's easy to use function as definition body, it's very simple, like :

	-- Define struct
	struct "MinMax" (function(_ENV)
		-- Define Members
		min = System.Number
		max = System.Number

		-- Define Validator
		function MinMax(self)
			assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
		end
	end)

	-- Define interface
	interface "IFPerson" (function(_ENV)
		-- Define event
		event "OnPropertyChanged"

		-- Define property
		property "Name" { Type = System.String, Event = "OnPropertyChanged" }
		property "AGe" { Type = System.Number, Event = "OnPropertyChanged" }

		-- Define method
		function Greet(self, target)
			print(("Hello %s, I'm %s."):format(target.Name, self.Name))
		end

		-- Define Initializer
		function IFPerson(self)
			print("Person Added : " .. self.Name)
		end
	end)

	-- Define class
	class "Student" (function(_ENV)
		inherit "System.Object"
		extend "IFPerson"

		-- Define event
		event "OnScoreChanged"

		-- Define property
		property Score { Type = System.Number, Event = "OnScoreChanged" }

		-- Define method
		function CheckScore(self)
			if self.Score >= 60 then
				print(self.Name .. " Pass")
			else
				print(self.Name .. " Fail")
			end
		end

		-- Define Constructor
		function Student(self)
			self.OnScoreChanged = self.OnScoreChanged + print
		end
	end)

The function has one parameter `_ENV`, it's used in Lua 5.2 to change the function's environment to the definition environment, the parameter name must be `_ENV`. 

The format also can be used in Lua 5.1, in this case, the parameter can be ignored, but to make sure your code can be run in both lua 5.1 & lua 5.2, just keep it.

The definition can also be a string, so, we can re-write the definition like :

	-- Define struct
	struct "MinMax" [[
		-- Define Members
		min = System.Number
		max = System.Number

		-- Define Validator
		function MinMax(self)
			assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
		end
	]]

	-- Define interface
	interface "IFPerson" [[
		-- Define event
		event "OnPropertyChanged"

		-- Define property
		property "Name" { Type = System.String, Event = "OnPropertyChanged" }
		property "AGe" { Type = System.Number, Event = "OnPropertyChanged" }

		-- Define method
		function Greet(self, target)
			print(("Hello %s, I'm %s."):format(target.Name, self.Name))
		end

		-- Define Initializer
		function IFPerson(self)
			print("Person Added : " .. self.Name)
		end
	]]

	-- Define class
	class "Student" [[
		inherit "System.Object"
		extend "IFPerson"

		-- Define event
		event "OnScoreChanged"

		-- Define property
		property Score { Type = System.Number, Event = "OnScoreChanged" }

		-- Define method
		function CheckScore(self)
			if self.Score >= 60 then
				print(self.Name .. " Pass")
			else
				print(self.Name .. " Fail")
			end
		end

		-- Define Constructor
		function Student(self)
			self.OnScoreChanged = self.OnScoreChanged + print
		end
	]]


Table As Definition
====

It's a little complex to use table as the definition. So let's see it one by one.


struct
----

There are three type of struct : 

* Member struct, the field with type settings like `System.Number` or table will be treated as struct member if the key is a string, the function whose key is number or the name of the struct will be used as the struct's validator, any other functions with string key will be used as struct's method.
	Since there is no means to give order for struct members, an attribute `System.__StructOrder__` can be used to give order for those members, so the system can know MinMax(1, 3) means { min = 1, max = 3 }.

		__StructOrder__ "min" "max"
		struct "MinMax" {
			min = System.Number,
			max = System.Number,

			function (self)
				assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
			end,
		}

		__StructOrder__ "min" "max"
		struct "MinMax" {
			min = { Type = System.Number, Require = true },
			max = { Type = System.Number, Require = true },

			function (self)
				assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
			end,
		}

	From r139 version, a new format is added to remove the usage or `__StructOrder__` :

		struct "MinMax" {
			{ Name = "min", Type = System.Number, Require = true },
			{ Name = "max", Type = System.Number, Require = true },

			function (self)
				assert(self.min <= self.max, "%s.min can't be greater than %s.max.")
			end,
		}

	So the system now know the member's orders, things like *Name*, *Type*, *Require* and *Default* in the member info-table are case ignored.


* Custom struct, custom struct means data that not tables, so it only need a validator definition and maybe a default value, don't give it a member type setting, that would change it's type to member struct. So, in the example, we define a struct ColorValue with default value 1 and a validator.

		-- Custom struct
		struct "ColorValue" {
			1,	-- Default value
			function (self)
				assert(type(self) == "number", "%s must be a number.")
				assert(self >= 0 and self <= 1, "%s must in [0-1].")
			end
		}

		-- Example
		__StructOrder__ "r" "g" "b"
		struct "Color" {
			r = ColorValue,
			g = ColorValue,
			b = ColorValue,
		}

		v = Color(1, 0.8, nil)
		print(v.r, v.g, v.b)	-- 1	0.8	1

* Array struct, if there is only one type defintion with number index, the struct would be treated as array struct, so just define array struct like:

		struct "Strings" {
			String,
			function (self)
				print(tostring(#self) .. " string contains in")
			end
		}

		-- Output: 3 string contains in
		v = Strings{"Test", "Another", "Final"}



Interface & class
----

It's almost the same about the interface and class's table definition. 

Tips: if _setfenv_ can be used in the lua environment, the table would be defined in a type definition environment, so you can use things like _Super_ & _This_ for constructor, but this can't be done in lua environment without setfenv, you need avoid to use _Super_ & _This_ in the table definition, we'll see how to do it in the [[Redefine features|redefine]].

* If the key is number :
	* If the value is class, it would be the super class for target class or required class for interface.
	* If the value is interface, the interface is extended by the class/interface.
	* If the value is string, the value will be treated as the class/interface's event name.
	* If the value is function, the function will be used as the class's constructor or the interface's initializer.

* If the key is string :
	* If the value is type settings like `System.Number`, this will be treated as property definition : `property "key" { type = value }`
	* If the value is a table, this will be treated as property definition : `property "key" value
	* If the value is function :
		* If the key is the name of the class/interface, it'll be used as constructor/initializer.
		* If the key is the meta-method's name like `__call`, `__index`, it'll be used as the class's meta-methods.
		* If the key is `Dispose`, it'll be used as the class/interface's dispose method.
		* Otherwise, the key-value will be treated as the class/interface's method.
	* Any other value the key will be treated as the event's name.

So, re-code the IFPerson & Student :

	-- Define interface
	interface "IFPerson" {
		-- Define event
		"OnPropertyChanged",

		-- Define property
		Name = { Type = System.String, Event = "OnPropertyChanged" },
		Age = { Type = System.Number, Event = "OnPropertyChanged" },

		-- Define method
		Greet = function (self, target)
			print(("Hello %s, I'm %s."):format(target.Name, self.Name))
		end,

		-- Define Initializer
		function (self)
			print("Person Added : " .. self.Name)
		end
	}
	-- Define class
	class "Student" {
		System.Object,
		IFPerson,

		-- Define event
		"OnScoreChanged",

		-- Define property
		Score = { Type = System.Number, Event = "OnScoreChanged" },

		-- Define method
		CheckScore = function (self)
			if self.Score >= 60 then
				print(self.Name .. " Pass")
			else
				print(self.Name .. " Fail")
			end
		end,

		-- Define Constructor
		function (self)
			self.OnScoreChanged = self.OnScoreChanged + print
		end
	}