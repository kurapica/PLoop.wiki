interface
====

In the PLoop system, the interface system is used to support multi-inheritance and other design purposes. The class can only inherited from one super class, but can extend from no-limit interfaces, also an interface can extend from other interfaces.

The definition of an interface is started with **interface** and end with **endinterface** :

	-- Define an interface with one property
	-- Any class extend from this interface should contains the event and the property
	interface "IFName"

		event "OnNameChanged"

		property "Name" { Type = System.String, Event = "OnNameChanged", Default = "Anonymous" }

	endinterface "IFName"

	-- Define an interface has one method and extend from the "IFName"
	-- So, the interface know the object should have a Name property of string type
	interface "IFGreet"
		extend "IFName"

		function Greet(self)
			print("Hi, I'm " .. self.Name)
		end

	endinterface "IFGreet"

Using the interface is like inherit from a class, the format is

	extend ( interface ) ( interface2 ) ( interface3 ) ...

	or

	extend "interface path" "interface2 path" "interface3 path" ...

	-- Define a class extend from the interfaces
	class "Person"
		-- so the Person class have one method and one property from the two interfaces
		-- Since the IFGreet extend IFName, [[extend "IFGreet"]] is enough.
		extend "IFName" "IFGreet"

	endclass "Person"

	obj = Person { Name = "Ann" }

	-- Output : Hi, I'm Ann
	obj:Greet()


Define an interface is just like define a class with little different :

* The interface can't be used to create objects.

* Defining events, properties, object methods are the same like Defining them in the class.

* Global method whose name is the interface name, is the initializer ,will receive object that created from the classes that extend from the interface without any other paramters, the initializer will be called by the system when the object is first created and already inited by the constructors of the class, also after the init-table is applied, so the initializer can be used to manage objects with same behaviors based on the object's settings.

		interface "IFProperty"
			event "OnPropertyChanged"

			local function OnPropertyChanged(self, old, new, prop)
				print( ("[%s] %s -> %s"):format(prop, tostring(old), tostring(new)) )
			end

			function IFProperty(self)
				self.OnPropertyChanged = self.OnPropertyChanged + OnPropertyChanged
			end
		endinterface "IFProperty"

		class "PropertyTest"
			extend "IFProperty"

			property "Value" { Type = System.Number, Event = "OnPropertyChanged"}
		endclass "PropertyTest"

		o = PropertyTest{ Value = 123 }

		-- [Value] 123 -> 456
		o.Value = 456

* No meta-methods can be defined in the interface.

* If we only give empty definitions of the features, so the class that extended from the interface must define them, there are two attribute used to describe those rules :

	* `System.__Require__`, used to describe the property or method must be override by the class.

			interface "IFA"
				import "System"

				__Require__() function testA() end
				__Require__() property "testB" {}

			endinterface "IFA"

			class "A"
				extend "IFA"
			endclass "A"

		You could get the error :

		stdin:12: A lack declaration of :
    		IFA - [Method]testA [Property]testB

	* `System.__Optional__`, used to describe the property or method should be override by the class, but not strict, it's no harm to keep it.

The PLoop system don't just bring in much keywords to increase features, using attribute is simple and more extendable.


Init & Dispose
----

In class, there may be a constructor, in interface, there may be a initializer, they are used to do the init jobs to the object, and when we don't need the object anymore, we need to clear the object, so it can be collected by the lua's garbage collector.

Normally, if in the definition, we use some table to cache the object's data, when clear the object, we should clear the cache tables, so no reference will keep the object away from garbage collector.

There is a special method used by all objects named **Dispose**, and any class, interface can define a **Dispose** method to clear reference for themselves.

Take one class as the first example :

	class "A"
		-- Used to store real name values
		_Name = {}

		-- Dispose
		function Dispose(self)
			-- remove the reference from _Name
			_Name[self] = nil
		end

		property "Name" {
			Get = function(self) return _Name[self] end,

			Set = function(self, name) _Name[self] = name end,

			Type = System.String,

			Default = "Anonymous",
		}
	endclass "A"

	obj = A { Name = "Jane" }

	-- Dispose the object
	obj:Dispose()
	obj = nil

If your class or interface won't add any reference to the object, there is no need to declare a **Dispose** method. And remember, the obj.Dispose is not A.Dispose, all objects use a same method, and the method would call the **Dispose** method that defined in the classes and interfaces.

So, that leave one problem, what's the order of the init and dispose in the inheritance system. Just an example will show :

	interface "IFA"
	    function Dispose(self)
	        print("IFA <-", self.Name)
	    end

	    function IFA(self)
	        print("IFA ->", self.Name)
	    end
	endinterface "IFA"

	interface "IFB"
	    function Dispose(self)
	        print("IFB <-", self.Name)
	    end

	    function IFB(self)
	        print("IFB ->", self.Name)
	    end
	endinterface "IFB"

	interface "IFC"
	    extend "IFB"

	    function Dispose(self)
	        print("IFC <-", self.Name)
	    end

	    function IFC(self)
	        print("IFC ->", self.Name)
	    end
	endinterface "IFC"

	class "A"
	    extend "IFA"

	    function Dispose(self)
	        print("A <-", self.Name)
	    end

	    function A(self, name)
	        self.Name = name
	        print("A ->", name)
	    end
	endclass "A"

	class "B"
	    inherit "A"
	    extend "IFC"

	    function Dispose(self)
	        print("B <-", self.Name)
	    end

	    function B(self, name)
	    	-- Don't forget call the super class's constructor
	    	Super(self, name)

	        print("B ->", name)
	    end
	endclass "B"

	obj = B("Test")
	print("-----------------------")
	obj:Dispose()

The result :

	A ->	Test
	B ->	Test
	IFA ->	Test
	IFB ->	Test
	IFC ->	Test
	-----------------------
	IFC <-	Test
	IFB <-	Test
	IFA <-	Test
	B <-	Test
	A <-	Test

So, the rule is :

* For the init :

	* The class's constructor would be called first, then the init-table if existed(Don't show in the example), the last is the interfaces's initializer.

	* The system would try to find the class's constructor, if existed, call it, if not, go to its super class, continue the search. The super class's constructor should be called by the child class's constructor.

	* No other parameter would be passed into the interfaces' initializer, the superclass's interface's initializer would be called first, and if the class has more than one interfaces, first extended will be called first.

* For the dispose :

	* The interface's dispose methods are called first, the order is reversed.

	* The class and its super class's dispose methods would be called later, the class's dispose method is called first, then the super class's.

	* There are no parameters for dipose methods.


How to use the interface
----

The oop system is used to describe any real world object into data, using the property to represent the object's state like person's name, birthday, gender and etc, using the methods to represent what the object can do, like walking, talking and more.

The class is used to descrbie a group of objects with same behaviors. Like **Person** for human beings.

The interface don't represent a group of objects, it don't know what objects will use the features of it, but it know what can be used by the objects.

Take the game as an example, to display the health points of the player, we may display it in text, or something like the health orb in the Diablo, and if using text, we may display it in percent, or some short format like '101.3 k'. So, the text or texture is the objects that used to display the data, and we can use an interface to provide the data like :

	interface "IFHealth"

		import "System"

		_IFHealthObjs = {}

		-- Object method, need override
		__Require__() function SetValue(self, value)
		end

		-- Interface method
		__Static__() function _SetValue(value)
			-- Refresh all objects's value
			for _, obj in ipairs(_IFHealthObjs) do
				obj:SetValue(value)
			end
		end

		-- Dispose
		function Dispose(self)
			-- Remove the object
			for i, obj in ipairs(_IFHealthObjs) do
				if obj == self then
					return table.remove(_IFHealthObjs, i)
				end
			end
		end

		-- Initializer
		function IFHealth(self)
			-- Register the object
			table.insert(_IFHealthObjs, self)
		end

	endinterface "IFHealth"

In the interface, an empty method **SetValue** is defined, it will be override by the classes that extended from the **IFHealth**, so in the **_SetValue** interface method, there is no need to check whether the object has a **SetValue** method.

And for a text to display the health point, if we have a **Label** class used to display strings with a **SetText** method to display, we can create a new class to do the job like :

	class "HealthText"
		inherit "Label"
		extend "IFHealth"

		-- Override the method
		function SetValue(self, value)
			self:SetText( ("%d"):format(value) )
		end
	endclass "HealthText"

So, when a **HealthText** object is created, it will be stored into the **_IFHealthObjs** table, and when the system call

	IFHealth._SetValue(10000)

The text of the **HealthText** object would be refreshed to the new value.


require
====

In some condition, the interface may require the object that extended it meet some requirement. Using the **require** keyword in the interface's definition, will force the interface|class must be extend|inherit from another interface|class. 

		class "Person" { Name = System.String }

		interface "IPerson" (function (_ENV)
			require "Person" -- so we know the object must have the Name property

			function Greet(self)
				print("Hi, I'm " .. self.Name)
			end
		end)

		-- Usage: extend (IPerson) : B should be sub-class of Person.
		class "B" { IPerson }