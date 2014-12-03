class
====

The core part of an object-oriented system is object. Objects have data fields (property that describe the object) and associated procedures known as method. Objects, which are instances of classes, are used to interact with one another to design applications and computer programs.

Class is the abstract from a group of similar objects. It contains methods, properties (etc.) definitions so objects no need to declare itself, and also contains initialize function to init the object before using them.


Define a new class
----

Let's use an example to show how to create a new class :

	class "Person"
	endclass "Person"

Like defining a struct, **class** keyword is used to start the definition of the class, it receive a string word as the class's name, and the **endclass** keyword is used to end the definition of the class, also it need the same name as the parameter, **class**, **endclass** and all keywords in the **PLoop** are fake keywords, they are only functions with some lua environment tricks, so we can't use the **end** to do the job for the best.

Also the class definition codes are running in a private environment just like defining struct types.

Now, we can create an object of the class :

	obj = Person()

Since the **Person** class is an empty class, the **obj** just works as a normal table with useless meta-table setting.


Method
----

Calling an object's method is like sending a message to the object, so the object can do some operations. Take the **Person** class as an example, redefine it :

	class "Person"

		function GetName(self)
			return self.__Name
		end

		function SetName(self, name)
			self.__Name = tostring(name)
		end

	endclass "Person"

Any global functions that defined in the class definition are the methods of the class's objects. The object methods should have **self** as the first parameter to receive the object.

Here two methods are defined for the **Person**'s objects. **GetName** used to get the person's name, and **SetName** used to set the person's name. The objects are lua tables with special metatable settings, so the name value are stored in the person object itself in the field **__Name**, also you can use a special table to store the name value like :

	class "Person"

		_PersonName = setmetatable( {}, { __mode = "k" } )

		function GetName(self)
			return _PersonName[self]
		end

		function SetName(self, name)
			_PersonName[self] = tostring(name)
		end

	endclass "Person"

Now, we can used it like :

	obj = Person()

	-- Thanks to lua's nature
	obj:SetName( "Kurapica" )

	-- Output : Hi Kurapica
	print( "Hi " .. obj:GetName() )

	-- Same like obj:GetName()
	-- The class can access any object methods as its field
	print( "Hi " .. Person.GetName(obj) )


Constructor
----

Well, it's better to give the name to a person object when objects are created. When define a global function with the class name, the function will be treated as the constructor function, like the object methods, it use **self** as the first parameter to receive the object, and all other parameters will be passed in.

	class "Person"

		-- Object Method
		function GetName(self)
			return self.__Name
		end

		function SetName(self, name)
			self.__Name = tostring(name)
		end

		-- Constructor
		function Person(self, name)
			self:SetName(name)
		end

	endclass "Person"

So, here we can use it like :

	obj = Person( "Kurapica" )

	-- Output : Hi Kurapica
	print( "Hi " .. obj:GetName() )

One class can have many constructors with different parameter settings, and so the object methods, those features will be introduced in the [[Overload system|overload]].

Class Method
----

When define an object method, we can access it by the class or the class' object like :

	obj = Person( "Kurapica" )

	-- Output : Hi Kurapica
	-- Equals to obj.GetName(obj)
	print( "Hi " .. obj:GetName() )

	-- Output : Hi Kurapica
	print( "Hi " .. Person.GetName(obj) )

You can get any object method from the class itself.That's very useful when define it's child-classes. But those object methods must receive an object of the class as it's first parameter.

In some condition, the methods should only be used by the class, the class's object can't access them, they are called class methods.

To define a class method, we should use `System.__Static__` attribute to describe the method is a static method.

As an example, we can use a class method to count the persons :

	import "System"

	class "Person"

		_PersonCount = 0

		-- Class Method
		__Static__() function _GetPersonCount()
			return _PersonCount
		end

		-- Object Method
		function GetName(self)
			return self.__Name
		end

		function SetName(self, name)
			self.__Name = tostring(name)
		end

		-- Constructor
		function Person(self, name)
			_PersonCount = _PersonCount + 1

			self:SetName(name)
		end

	endclass "Person"

	obj = Person("A")
	obj = Person("B")
	obj = Person("C")

	-- Output : nil
	print(obj._GetPersonCount)

	-- Output : Person Count : 3
	print("Person Count : " .. Person._GetPersonCount())


Notice a global variable **_PersonCount** is used to count the persons, it's private to the definition environment, so you won't get it in **_G**.


Property
----

Properties are used to access the object's state, like **name**, **age** for a person. Normally, we can do this just using the lua table's field, but that lack the value validation and we can't track how and when the states are changed. So, the property system was bring in like other oop systems.

As an example, we could define a **Name** property for the **Person** class, so the object don't need to use **GetName** and **SetName** to do the job.

To avoid conflict, we use a new namespace for a new **Person** class, when learn the class's re-definition, you'll know why.

	namespace "TestNS"
	import "System"

	-- Keep the previous class away
	Person = nil

	class "Person"
		property "Name" { Type = String }
		property "Age" { Type = Number }
	endclass "Person"

	o = Person()

	-- Output : string	""
	print(type(o.Name), ('%q'):format(o.Name))

	-- Output : 0
	print(o.Age)

	o.Name = "Kurapica"

	-- Output : Kurapica
	print(o.Name)

	-- Output : _Person_Name	Kurapica
	for k, v in pairs(o) do print(k, v) end

	-- Error : Name must be a string, got number.
	o.Name = 123

To define a **property**, line started with **property** keyword, then the property's name, the end is a table contains the definitions.

Normally, a property need a type to declare what value it can contains, for the **Name** property, it can only accept string values, so, in the table, we set `Type = String`, also can be `type = String`, the **Type** key is case ignored, no matter you use `type = String` or 'TYPE = String`. Then, when we run `o.Name = 123`, the value is not a string, it failed.

In the code `print(type(o.Name), ('%q'):format(o.Name))` and `print(o.Age)`, we can see, the **Name** and **Age** has default values, since the **Name** property can only accept string values, the system'll give it a default value - the empty string, for the **Age** property, only number can be accepted, so the default value is 0, and if it only accept boolean values, the default value is false.

Also you can set the default value what you like :

	class "Person"
		import "System"

		property "Name" { Type = String, Default = "Anonymous" }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

Using **default** key to set the default value for the property, case ignored. The value must can pass the validation of the type setting, or it'll be changed to nil.

And in the code `for k, v in pairs(o) do print(k, v) end`, we can find the real field that store the **Name** property's value is **_Person_Name**. Also, you change it like :

	class "Person"
		import "System"

		property "Name" { Type = String, Default = "Anonymous", Field = "__Name" }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	o.Name = "Kurapica"

	-- Output : __Name	Kurapica
	for k, v in pairs(o) do print(k, v) end

So, using **Field** (case ignored), you can make sure which field is used to store the values. If you don't care, just leave it to the default settings.

The settings above can only make sure the value can be validated(type setting), and existed(default settings), it can't track when the property has been accessed. In the definition table, we can use **Get** / **Set** key to set functions like :

	class "Person"
		import "System"

		property "Name" {
			Set = function(self, name)
				-- the name is validated by the type setting
				-- So here no need to check the name type
				if name ~= self.Name then
					print("Name is changed from " .. self.Name .. " to " .. name)

					-- Don't use self.Name = name, it will cause infinite recycle
					self.__Name = name
				end
			end,

			Type = String,
			Default = "Anonymous",
			Field = "__Name",
		}

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	-- Output : Name is changed from Anonymous to Mary
	o.Name = "Mary"

It may be strange that define a **Set** method with the **Field** settings, so, we can give it a **Get** method too.

	class "Person"
		import "System"

		property "Name" {
			Set = function(self, name)
				-- the name must pass the type validation, then send to here
				-- So, I know name is a string
				if name ~= self.Name then
					print("Name is changed from " .. self.Name .. " to " .. name)

					-- Don't use self.Name = name, it will cause infinite recycle
					self.__Name = name
				end
			end,

			Get = function(self)
				return self.__Name
			end,

			Type = String,
			Default = "Anonymous",
		}

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

Some authors may like using **GetName** and **SetName** methods, and if you do, it's very simple to work with the property system, here is an example :

	class "Person"

		function GetName(self)
			return self.__Name
		end

		-- setName or SetName, both ok
		function setName(self, name)
			if type(name) == "string" and name ~= self.Name then
				print("Name is changed from " .. self.Name .. " to " .. name)

				self.__Name = name
			end
		end

		property "Name" { Type = String, Default = "Anonymous" }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	-- Output : Name is changed from Anonymous to Kite
	o.Name = "Kite"

So, the **setName** is used as the **Set** method for the **Name** property, and the **GetName** is used as the **Get** method.

If the property has no **Field** settings, and no **Get** method, it'll check **Get** + property's name or **get** + property's name, if the class has such method, it'll be used as the **Get** method, the same thing will be done for the **Set** part.

BTW, the automatically methods scan works a little complex if the property's type is **System.Boolean**, not only **Get** + propert's name and **Set** + property's name should be scanned, **is** / **Is** + property's name also would be scanned for **Get** method. And if the property name is like **noun + adj**, and the **adj** is converted from a **verb**, the **Is + verb + noun** will be scanned for **Get**, and the **verb + noun** will be scanned for the **Set**, for an example : property's name is **FlagDisabled**, it can receive **DisableFlag** as the **Set** method and **IsFlagDisabled** or **IsDisableFlag** will be used as the **Get**, it's a little complex and just for lazy guys, you can just ignore it. An example :

	class "Flag"
		function DisableFlag(self, flag)
			print("The object is " .. (flag and "disabled" or "enabled" ))

			self.__Flag = flag
		end

		function IsFlagDisabled(self)
			return self.__Flag
		end

		property "FlagDisabled" { Type = System.Boolean }
	endclass "Flag"

	o = Flag()

	-- Output : The object is disabled
	o.FlagDisabled = true

You may think those automatically methods scan not steady, so you can set it yourself :

	class "Person"

		function GetName(self)
			return self.__Name
		end

		-- It's setName not SetName, that's ok
		function setName(self, name)
			if type(name) == "string" and name ~= self.Name then
				print("Name is changed from " .. self.Name .. " to " .. name)

				self.__Name = name
			end
		end

		property "Name" { Type = String, Default = "Anonymous", Get = "GetName", Set = "SetName" }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

You may ask why not using

	class "Person"

		function GetName(self)
			return self.__Name
		end

		-- It's setName not SetName, that's ok
		function setName(self, name)
			if type(name) == "string" and name ~= self.Name then
				print("Name is changed from " .. self.Name .. " to " .. name)

				self.__Name = name
			end
		end

		property "Name" { Type = String, Default = "Anonymous", Get = GetName, Set = SetName }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

Yes, both works, the first definition would use the object's methods as the accessor, and the second definiton use the **GetName** and **setName** function directly, when using another class that inherited from the **Person** class, and override the **GetName** method, in the second definition, the object can't use the newest **GetName** method for it's **Name** property, that would cause some problem.

At last, let's see how to declare a read-only or wirte-only property.

* Read-only property : No **Field**, no **Set** (include automatically methods scan) or **Set** is false
* Write-only property : No **Field**, no **Get**  (include automatically methods scan) or **Get** is false

Set **Get** or **Set** to false will block the automatically methods scan :

	class "Person"

		function GetName(self)
			return self.__Name
		end

		-- It's setName not SetName, that's ok
		function setName(self, name)
			if type(name) == "string" and name ~= self.Name then
				print("Name is changed from " .. self.Name .. " to " .. name)

				self.__Name = name
			end
		end

		property "Name" { Type = String, Default = "Anonymous", Set = false }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	-- Error : Name can't be written.
	o.Name = "Mike"


Property Handler
----

Let's take a look at previous example, the **SetName** method is just used to notify the name is changed, compare old and new value, set value to field, all is so common that you wouldn't want to write many times if you have many properties.

A new setting is added for property named **Handler**, its value is a function, used to receive the new value, old value and property name as its parameters when the property's value is changed.With it, you don't need to know which field is used by the property :

	class "Person"
		local function setName(self, new, old, prop)
			return print(("%s is changed from %s to %s"):format(prop, old, new))
		end

		property "Name" { Type = String, Default = "Anonymous", Handler = setName }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	-- Output : Name is changed from Anonymous to Kite
	o.Name = "Kite"

The code is more clear now, the **Handler** is used for the class to do inner jobs by itself, we'll see how object can handle the property changes with events at later.

The **Handler** can be a function, also can be the class's object method name, so the method could be used to handle the property value changes like :

	class "Person"

		function DisplayInfo(self)
			print(("Name : %s\nAge : %d"):format(self.Name, self.Age))
		end

		property "Name" { Type = String, Default = "Anonymous", Handler = "DisplayInfo" }

		property "Age" { Type = Number, default = 99 }

	endclass "Person"

	o = Person()

	-- Output : 
	-- Name : Kite
	-- Age : 99
	o.Name = "Kite"

When using the method name, the property would change it to the real method when the class finished definition, so `Handler = "DisplayInfo"` just means `Handler = DisplayInfo`, unlike `Set = "SetName"`, the **Handler** won't use child class's method. 

Be aware the diff between the **Set** and the **Handler**, **Set** is used to set the property's value, **Handler** is used to handle the changes of the property value.


Static Property
----

Like the static method, static properties can also be defined, normally they are read-only global const values, but also can be read & write for some special purpose.

	require "PLoop"

	import "System"

	class "A"
		__Static__() property "Name" {
			Default = "Test",
			Type = String,
			Handler = function (cls, new, old, prop)
				print(("%s.%s is changed from %s to %s"):format(tostring(cls), prop, old, new))
			end,
		}

		__Static__() property "ClassName" {
			Default = "A",
			Set = false,
		}
	endclass "A"

	-- Output : A.Name is changed from Test to 123
	A.Name = "123"

	-- Output : A
	print(A.ClassName)

	-- Error : ClassName can't be written.
	A.ClassName = 123

So, to define a read-only property, you only need to define the `default` value and set the `Set` to false.


Init table
----

When create an object, and set it's properties like

	o = Person()

	o.Name = "Kite"
	o.Age = 23

It's weird, and sometimes, we may keep the informations in some table loaded from files, like

	info = {
		[1] = { Name = "Kite", Age = 23 },
	}

	o = Person()

	o.Name = info[1].Name
	o.Age = info[1].Age

It would be better if we can build an object from the info table. Normally, you can do it by give a constructor to the **Person** class to handle it, but when you have many classes, you can do it with the init table system.

If the class has no constructor, an init table can be used when creating objects :

	namespace "TestInitTableNS"

	-- Keep the previous class away
	Person = nil

	class "Person"
		property "Name" { Type = System.String }
		property "Age" { Type = System.Number }
	endclass "Person"

	-- Create a person object with init settings
	o = Person { Name = "Kite", Age = 23, Gender = "Female" }

	-- Output : Kite	23	Female
	print(o.Name, o.Age, o.Gender)

	info = {
		[1] = { Name = "Jane", Age = 21 },
	}

	o2 = Person( info[1] )

	-- Output : Jane	21
	print(o2.Name, o2.Age)


Anything in the init table would be passed into the object like :

	for k, v in pairs(init) do
		self[k] = v
	end

 Normally, you can't use init table on a class with constructors, but we'll see how to make it works with the [[overload system|overload]].


Event
----

The events are used to let the outside know changes happened in the objects. The outside can access the object's properties to know what's the state of the object, and call the method to manipulate the objects, but when some state changes, like click on a button, the outside may want know when and how those changes happened, and the event system is used to provide such features, it's used by the objects to send out messages to the outside.

	event "name"

The **event** keyword is used to declare an event with the event name. So, here we declare an event **OnNameChanged** fired when the **Person**'s **Name** property is changed.

	class "Person"

		-- Event
		event "OnNameChanged"

		local function setName(self, new, old, prop)
			-- Fire the event with arguments
			return self:OnNameChanged(old, new)
		end

		property "Name" { Type = String, Default = "Anonymous", Handler = setName }
		property "Age" { Type = Number, default = 99 }
	endclass "Person"

	o = Person()

	-- Define a handler for the event
	function o:OnNameChanged(old, new)
		print("The name is changed from " .. old .. " to " .. new)
	end

	-- Output : The name is changed from Anonymous to Ann
	o.Name = "Ann"

It looks like we just give the object a **OnNameChanged** method, and call it when needed. The truth is the **self.OnNameChanged** is an object. It's used to control all the object's event handlers (functions) for the event, there are two event handler types :

* Stackable event handler

* Normal event handler

So, let's use an example to show the different :

	obj = Person()

	-- Stackable event handler
	obj.OnNameChanged = obj.OnNameChanged + function(self, old, new)
		print("Stack 1 : ", old, new)
	end

	-- Normal event handler
	function obj:OnNameChanged(old, new)
		print("Normal 1 : ", old, new)
	end

	-- Another global stackable event handler
	function OnNameChangedHandler(self, old, new)
		print("Stack 2 : ", old, new)
	end

	obj.OnNameChanged = obj.OnNameChanged + OnNameChangedHandler

	-- Another normal event handler
	obj.OnNameChanged = function(self, old, new)
		print("Normal 2 : ", old, new)
	end

	-- The last stackable event handler
	obj.OnNameChanged = obj.OnNameChanged + function(self, old, new)
		print("Stack 3 : ", old, new)
	end

	obj.Name = "Kurapica"

	print("------------------")

	obj.OnNameChanged = obj.OnNameChanged - OnNameChangedHandler

	obj.Name = "Another"

	print("------------------")

	-- A handler return true
	obj.OnNameChanged = obj.OnNameChanged + function(self, old, new)
		print("Stack 4 : ", old, new)

		return true
	end

	obj.Name = "Last"

Here is the result :

	Stack 1 : 	Anonymous	Kurapica
	Stack 2 : 	Anonymous	Kurapica
	Stack 3 : 	Anonymous	Kurapica
	Normal 2 : 	Anonymous	Kurapica
	------------------
	Stack 1 : 	Kurapica	Another
	Stack 3 : 	Kurapica	Another
	Normal 2 : 	Kurapica	Another
	------------------
	Stack 1 : 	Another	Last
	Stack 3 : 	Another	Last
	Stack 4 : 	Another	Last


So, we can get detail from the example :

* There can be many stackable event handlers, handlers can be added or removed by + / -.

* There can be only one normal event handler, older one will be replaced by the new one.

* When an event is fired, the stackable event handlers are called at the first time, first registered first be called, the normal event handler will be the last.

* Any handler return true will stop the calling operation, any handlers after it won't be called.


It's not good to use the **EventHandler** directly, anytime access the object's **EventHandler**, the object will create the **EventHandler** when not existed. So, fire an event without any handlers will be a greate waste of memory. There are two ways to solve it :

* Using **System.Reflector.FireObjectEvent** API, for the previous example :

		self:OnNameChanged(oldName, self.Name)

		-- Change to

		System.Reflector.FireObjectEvent(self, "OnNameChanged", oldName, self.Name)

	Or just add a **Fire** method in your class like :

		class "Person"

			-- Event
			event "OnNameChanged"

			local function setName(self, new, old, prop)
				-- Fire the event with arguments
				return self:Fire("OnNameChanged", old, new)
			end

			property "Name" { Type = String, Default = "Anonymous", Handler = setName }
			property "Age" { Type = Number, default = 99 }

			-- Add the API as the object method
			Fire = System.Reflector.FireObjectEvent
		endclass "Person"

* Inherit from **System.Object**, then using the **Fire** method :

		class "Person"
			inherit "System.Object"  -- Explained later

			-- Event
			event "OnNameChanged"

			local function setName(self, new, old, prop)
				-- Fire the event with arguments
				return self:Fire("OnNameChanged", old, new)
			end

			property "Name" { Type = String, Default = "Anonymous", Handler = setName }
			property "Age" { Type = Number, default = 99 }

		endclass "Person"

The inheritance Systems is a powerful feature in the object-oriented program, it makes the class can using the features defined in its super class.

Here, the **System.Object** class is a class that should be other classes's super class, contains some useful methods, the **Fire** method is used to fire an event, it won't create the **EventHandler** object when not needed.

BTW. **__Events** field in the object is used to keep the event handler objects, so don't use this field for other purpose.


Propety - Event
----

In the previous example, we using the **Handler** to fire the **OnNameChanged** event, it's also a common action for many classes, and we can replace it by a property setting to save time.

We can just bind an **Event** to the property, like :

	class "Person"
		-- Declare the event
		event "OnNameChanged"

		-- Bind the event to the property
		property "Name" { Type = System.String, Default = "Anonymous", Event = "OnNameChanged" }

	endclass "Person"

It's very simple, just using **Event** field point to the event's name. So, let's use it :

	o = Person()

	o.OnNameChanged = function (self, new, old, prop)
		print(("[%s] %s -> %s "):format(prop, old, new))
	end

	-- Ouput : [Name] Anonymous -> Ann
	o.Name = "Ann"

Like the **Handler**, from the result, you can see the parameters of the event, 1st is **new** value, 2nd is **old** value, 3rd is the property's name.In some case we can handle all property changes in one event :

	class "Person"
		-- Declare the event
		event "OnPropertyChanged"

		-- Bind the event to the property
		property "Name" { Type = System.String, Default = "Anonymous", Event = "OnPropertyChanged" }
		property "Age" { Type = System.Number, Default = 1, Event = "OnPropertyChanged" }

	endclass "Person"

	o = Person()

	o.OnPropertyChanged = function (self, new, old, prop)
		print(("[%s] %s -> %s "):format(prop, old, new))
	end

	-- Ouput : [Name] Anonymous -> Ann
	o.Name = "Ann"

	-- Ouput : [Age] 1 -> 22
	o.Age = 22

We can see, the **Handler** is used by the class, and the **Property-Event Binding** is used by the object.

By the way, we also can make class handle the property changes by **Event** system :

	class "Person"
		-- Declare the event
		event "OnNameChanged"

		-- Bind the event to the property
		property "Name" { Type = System.String, Default = "Anonymous", Event = "OnNameChanged" }

		local function OnNameChanged(self, new, old, prop)
			print(("[%s] %s -> %s "):format(prop, old, new))
		end

		function Person(self)
			-- Using stackable event handler
			self.OnNameChanged = self.OnNameChanged + OnNameChanged
		end
	endclass "Person"

Normally, if your class is created to be inherited by other classes, you should use the stackable event handler, so the child-classes can stack more event handler to it. The **Handler** is only good for final classes just to save memory and keep code clear.

If the property has a **Set** method, the system would do nothing, so the event won't be fired, you should fire event by yourself.

If the bind-event doesn't existed, the class will create the event to make life easier :

	require "PLoop"

	import "System"

	class "Person"
		property "Name" { Type = String, Event = "OnNameChanged" }
	endclass "Person"

	obj = Person{ Name = "King", OnNameChanged = print }

	-- Output : table: 0088F1C8	Ann	King	Name
	obj.Name = "Ann" 


Meta-method
----

In lua, a table can have many metatable settings, like **__call** use the table as a function, more details can be found in [Lua 5.1 Reference Manual](http://www.lua.org/manual/5.1/manual.html#2.8).

Since the objects are lua tables with special metatables set by the PLoop system, setmetatable can't be used to the objects. But it's easy to provide meta-method for the objects, take the **__call** as an example :

	class "Person"

		-- Property
		property "Name" { Type = System.String, Default = "Anonymous" }

		-- Meta-method
		function __call(self, name)
			print("Hello, " .. name .. ", it's " .. self.Name)
		end

	endclass "Person"

So, just declare a global function with the meta-method's name, and it can be used like :

	obj = Person { Name = "Dean" }

	-- Output : Hello, Sam, it's Dean
	obj("Sam")

All metamethod can be used include the **__index** and **__newindex**. Also a new metamethod used by the PLoop system : **__exist**, the **__exist** method receive all parameters passed to the constructor, and decide if there is an existed object, if true, return the object directly.

	class "UniquePerson"

		_PersonStorage = setmetatable( {}, { __mode = "v" })

		-- Constructor
		function UniquePerson(self, name)
			_PersonStorage[name] = self
		end

		-- __exist
		function __exist(name)
			return _PersonStorage[name]
		end

	endclass "UniquePerson"

So, here is a test :

	print(UniquePerson("A"))

Run the test anytimes, the result will be the same.


Inheritance
----

The inheritance system is the most important system in an oop system. In the PLoop, it make the classes can gain the object methods(not class methods), properties, events, meta-methods and constructor settings from its superclass.

The format is

	inherit ( superclass )

	or

	inherit "superclass path"

The **inherit** keyword can only be used in the class definition. In the previous example, the **Person** class inherit from **System.Object** class, so it can use the **Fire** method. One class can only have one super class.

* In many scene, the class should override its superclass's method, and also want to use the origin method in it. The key features is, in the class definition, a var named **Super** can be used as the superclass, so here is an example :

		class "A"

			function Print(self)
				print("Here is A's Print.")
			end

		endclass "A"

		class "B"
			inherit "A"

			function Print(self)
				-- Call the super class's method
				Super.Print( self )

				print("Here is B's Print.")
			end

		endclass "B"

		-- Test part
		obj = B()

		obj:Print()

	So, we got

		Here is A's Print.
		Here is B's Print.

	It's all right if you want keep the origin method as a local var like(don't keep it as global, it'll be considered as a new object method) :

		class "B"
			inherit "A"

			local oldPrint = Super.Print

			function Print(self)
				oldPrint( self )

				print("Here is B's Print.")
			end

		endclass "B"

	But when redefine the **A** class, the **oldPrint** would point to an old version **Print** method, it's better to avoid, unless you don't need to redefine any features.

* Like the object methods, override the metamethods is the same, take **__call** as example, **super.__call** can be used to retrieve the superclass's **__call** metamethod.

* If the child class has no constructor, its super class's constructor would be used if existed.If the child has it's own constructor, the system won't call its super class's constructor, so the child class should call super's constructor itself, the reason will be discussed in the [[overload system|overload]].

		class "A"
			function A(self, ...)
				print ("[A]" .. tostring(self), ...)
			end
		endclass "A"

		class "B"
			inherit "A"

			function B(self, ...)
				-- call Super to init the object with parameters
				Super(self, ...) -- Don't use A(self), it would create a new object of class A, Super ~= A

				print("[B]" .. tostring(self))
			end
		endclass "B"

		obj = B(1, 2, 3)

	Ouput :

		[A]table: 0x7feb88628980	1	2	3
		[B]table: 0x7feb88628980


* Focus on the event handlers, so why need two types, take an example first :

		class "Person"
			event "OnNameChanged"

			property "Name" { Type = System.String, Event = "OnNameChanged" }

			property "GUID" {
				Field = "__GUID", Type = System.String,

				Get = function(self)
					-- Create a guid if not set
					if not self.__GUID then
						math.randomseed(os.time())

						local guid = ""

						for i = 1, 8 do
							guid = guid .. ("%04X"):format(math.random(0xffff))

							if i > 1 and i < 6 then
								guid = guid .. "-"
							end
						end

						self.__GUID = guid
					end

					return self.__GUID
				end,
			}
		endclass "Person"

	Here is a **Person** class's definition, it has two properties, one **Name** used to storage a person's name, a **GUID** used to mark the unique person, so we can diff two person with the same name. When a new person add to the system, we create the object with a new guid like :

		person = Person { Name = "Jane" }

		data = data or {}

		table.insert(data, {
			Name = person.Name,
			GUID = person.GUID,	-- Now new guid is generated when need
		})

	And a new guid is created for the person like 'C2022B9F-ADC2-BBA6-B911-2F670757AD12', then we can save the person's data to somewhere, and when we need we could read the data, and create the person again like :

		person = Person { Name = "Jane", GUID = "C2022B9F-ADC2-BBA6-B911-2F670757AD12" }

	The **Person** class is a simple class used as the root class, we can create many child-class like **Child** and **Adult**, so **Child** should have a **Guardian** property point to another person object, and so on.

	There is an event **OnNameChanged** that fired when the person's name is changed. Now we define a **Member** class inherited from the **Person**, also it will count person based on the name.

		class "Member"
			inherit "Person"

			import "System"

			_NameCount = {}

			-- Class Method
			function _GetMemberCount(name)
				return _NameCount[name] or 0
			end

			-- Event handler
			local function OnNameChanged(self, old, new)
				-- Don't forget the Name property has a default value
				if old and old ~= "" then
					_NameCount[old] = _NameCount[old] - 1
				end

				if new then
					_NameCount[new] = (_NameCount[new] or 0) + 1
				end
			end

			-- Constructor
			-- The first line is an attribute object used to describe the next constructor is a 0-arguments constructor
			-- so the the class can still use the init-table feature(as there is no constructor can receive a table as argument)
			-- The constructor would be called before the init-table is used
			-- More details will be discussed later
			__Arguments__{}
			function Member(self)
				-- binding stackable event handler in class constructor
				self.OnNameChanged = self.OnNameChanged + OnNameChanged
			end
		endclass "Member"

	So, in the **Member** class, a stackable handler is added for the object, normally, the stackable handler is used in the child-class's definition, so the child-class won't remove any handler added by its super classes.

	And for the final using, normal handler is easy to write, and the user won't need to know anything about the stackable handlers.

		a = Member { Name = "Jane" }

		function a:OnNameChanged(old, new)
			print(old .. " rename to " .. new)
		end

		-- Output : Jane rename to Ann
		a.Name = "Ann"

		b = Member { Name = "Ann" }
		c = Member { Name = "King" }

		-- Output : Member count for 'Ann' : 2
		print("Member count for 'Ann' : " .. Member._GetMemberCount( "Ann" ))