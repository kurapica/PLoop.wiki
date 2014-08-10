The Performance & `__Cache__`
====

Unlike other light-weight lua oop system, the **PLoop** is a heavy one. The system give lots of features to help the developers to define class, interface, struct and enums. So a problem is how the performance of the system.

First, let's take a simple class :

	A_Prototype = {}
	A_Prototype.__index = A_Prototype
	function A_Prototype.New(tbl)
		return setmetatable(tbl or {}, A_Prototype)
	end
	function A_Prototype:Test(time)
		local sum = 0
		for i = 1, time do
			sum = sum + i
		end
	end

Here is a simple lua class 'A_Prototype', we can use `A_Prototype.New()` to create a new object, the object have only one method `Test`. It's a very simple class, so we can use it to compare with the **PLoop** system.

Now we create some classes with inheritance path, so it will make the class a little complex:

	class "A"
		-- So the two class use same method
		Test = A_Prototype.Test
	endclass "A"

	class "B" inherit "A" endclass "B"
	class "C" inherit "B" endclass "C"

The class **C** is inherited form the class **B** which is inherited from **A**. Now we'll use the object created from **A_Prototype** and **C** to compare them.

	-- A test function
	function Test(time, obj, weight)
		local start = os.time()
		for i = 1, time do
			obj:Test( weight )
		end
		print("Test Cost", os.time() - start)
	end

The **Test** function take the three arguments:

* time - the count time to call the object's method
* obj  - the object that its **Test** method should be called
* weight - the amount of calculation, the bigger means the method should take more time to run

Now, we can do some test 

	objA = A_Prototype.New()
	objC = C()

	print("-----------------")
	print("Test A_Prototype")
	Test(1e7, objA, 1)


	print("-----------------")
	print("Test Class C")
	Test(1e7, objC, 1)

Here is the result :

	-----------------
	Test A_Prototype
	Test Cost	1
	-----------------
	Test Class C
	Test Cost	4

So, the cost of the **PLoop** is four times for the simple time, let's increase the weight :


	objA = A_Prototype.New()
	objC = C()

	print("-----------------")
	print("Test A_Prototype")
	Test(2e6, objA, 100)


	print("-----------------")
	print("Test Class C")
	Test(2e6, objC, 100)

Here is the result :

	-----------------
	Test A_Prototype
	Test Cost	3
	-----------------
	Test Class C
	Test Cost	3

It's almost the same cost. 

Because the **PLoop** object's `__index` meta-method should consider about **Method**, **Property** and **Event**, the cost is almost 4 times to simple class that only use table as the `__index`. 

In the previous example, the **A_Prototype** cost 1 second, and **Class C** cost 4 second, and in the next example, the **Test** method's weight is 100, and the meta-method cost is too small to diff, we can see the results are almost the same.


`System.__Cache__`
----

Now, we change the **Class A**'s definition like :

	import "System"

	System.__Cache__()
	class "A" endclass "A"

Now, we test it again :

	objA = A_Prototype.New()
	objC = C()

	print("-----------------")
	print("Test A_Prototype")
	Test(1e7, objA, 50)


	print("-----------------")
	print("Test Class C")
	Test(1e7, objC, 50)

Here is the result :

	-----------------
	Test A_Prototype
	Test Cost	7
	-----------------
	Test Class C
	Test Cost	6

The **Class C**'s object is a little faster than the **A_Prototype**'s object. 

The key is the `System.__Cache__` attribute, the attribute can be used to mark class, interface or their object method as auto-cached features.

* If class is auto-cached, its object would store any object method that it accessed :

		import "System"

		System.__Cache__()
		class "A"
			function MethodA(self) end
		endclass "A"

		obj = A()

		-- Output : nil	function: 00462B78	function: 00462B78
		print( rawget(obj, "MethodA"), obj.MethodA, rawget(obj, "MethodA") )

* If object method is auto-cached, it'll be stored to the object when the object is created :

		class "B"
			import "System"

			__Cache__()
			function MethodB(self) end
		endclass "B"

		obj = B()

		-- Output : function: 00463DB0
		print( rawget(obj, "MethodB"))

* If the interface is auto-cached, all its object method would be marked as auto-cached :

		import "System"

		System.__Cache__()
		interface "IFC"
			function MethodIFC(self)end
		endinterface "IFC"

		class "C"
			extend "IFC"

			function MethodC(self) end
		endclass "C"

		obj = C()

		-- Output : function: 006C9100	nil	function: 006019D8	nil
		print( rawget(obj, "MethodIFC"), rawget(obj, "MethodC"), obj.MethodC, rawget(obj, "MethodC"))

Store the methods in the object should increase the performance of your program, but it'll cause some trouble when re-define the class, the object won't get the newest object method, since it can only find the old one in itself.

	import "System"

	System.__Cache__()
	class "TestA"
		function Hello(self)
			print("Hello Lua")
		end
	endclass "TestA"

	obj = TestA()

	-- Output : Hello Lua
	obj:Hello()

	class "TestA"
		-- Make a new version Hello, but obj won't know it
		function Hello(self)
			print("Hello PLoop")
		end
	endclass "TestA"

	-- Output : Hello Lua
	obj:Hello()

If a class is marked auto-cached, its child-classes would also be auto-cached, so you can create one root class to toggle the auto-cached ability for your whole system.