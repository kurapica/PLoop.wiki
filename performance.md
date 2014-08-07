The Performance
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
	function Test(time, obj)
		local start = os.time()
		for i = 1, time do
			obj:Test( time )
		end
		print("Test Cost", os.time() - start)
	end

	objA = A_Prototype.New()
	objC = C()

	print("-----------------")
	print("Test A_Prototype")
	Test(20000, objA)


	print("-----------------")
	print("Test Class C")
	Test(20000, objC)

Here is the result :

	-----------------
	Test A_Prototype
	Test Cost	8
	-----------------
	Test Class C
	Test Cost	8

The cost is the same.

And if we change the 20000 to 30000, here is the result :

	-----------------
	Test A_Prototype
	Test Cost	19
	-----------------
	Test Class C
	Test Cost	18

They are almost the same.


The definition and the usage
----

The **PLoop** system only put heavy part on the class and other features' definition, it'll cost more memory usage and more time to define them, but after they are created, the usage of their objects would be the same like the other light-weight lua oop system except the **property** and **event** system.

In the attribute system, we should see how to improve the performance and other interesting features of the **PLoop**.