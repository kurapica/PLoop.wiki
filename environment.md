Definition Environment
====

In the **PLoop** system, definition environment is created every time when you start a class, interface or struct definition. For now, I'll show you the details about those environments, they are just lua tables's with special meta-method settings.


Global variables accessing
----
Here is a simple test :

	TestString = "Hello World"

	class "A"
		-- Environment 'A1'
		print("Step 1", TestString)

		TestString = "Hello Lua"

		class "B"
			-- Environment 'A3'
			print("Step 2", TestString)
		endclass "B"
	endclass "A"

	class "A"
		-- Environment 'A2'
		print("Step 4", TestString)

	endclass "A"

The result is :

	Step 1	Hello World
	Step 2	Hello Lua
	Step 3	Hello World

Here the `TestString` is defined in the global environment `_G`. The `A1`, `A2` and `A3` environment can access any global variables that defined outside, the `TestString` is changed in the `A1`, but we can see in the `A2`, the `TestString`'s value is still `Hello World`, since the `A1` is an standalone environment, the variable assignment only happened in the `A1`. And the `A3` will find the `TestString` is `Hello Lua`, because its outside is the `A1`.


Auto-Cache
----

The environment also can store any global variables defined outside so it can be quickly accessed the next time. But the auto-cache mechanism works a little complex.

	TestString = "Hello World"

	class "C"
		print("Step 1", TestString)

		_Count = 1	-- used to count step

		function Hello(self)
			_Count = _Count + 1
			print("Step " .. _Count, TestString)
		end
	endclass "C"

	obj = C()

	TestString = "Hello Lua"

	-- Step 2
	obj:Hello()

	TestString = "Hello PLoop"

	-- Step 3
	obj:Hello()

Here is the result:

	Step 1	Hello World
	Step 2	Hello Lua
	Step 3	Hello Lua

The definition environment auto-cache system works based on the state of it.

* When defining the feature, the definition environment won't auto-cache any features, so some one-time access wouldn't cause too many useless variables be stored in it, and that would block the garbage collect.
* After the feature is defined, any accessed global variables that defined outside would be auto-cached, so the step 2 & 3 print the same text. When you need the newest value outside, you should use it like `_G.TestString`.

The auto-cache system is used to reduce the `__index` meta-method call for the definition environment, in some screen, the cost is to high to ignore.


Method Storage
----

Any global function that defined in the definition environment would be treated as the feature's method( whether class method or object method).

When the method is defined, it won't be stored in the definition environment, there are some benefits in it:

* The override system can be finished. The **PLoop** system is using `__newindex` meta-method to know when and where the method is created, if the method is stored in the definition environment, the system won't know an overload method is created after the first one.
* Since normally the methods are called by the object or class(interface) itself, store them in the definition environment won't boost anything and only cost more memory usage.
* After the feature's definition, if any methods is accessed in the definition environment, it'll be auto-cahced, so it can be quick accessed the next time since it's needed by other methods.

	class "A"
		-- Environment 'A1'
		function DoJob(self)
		end

		print("Step 1", getfenv(1).DoJob, rawget(getfenv(1), "DoJob"))
	endclass "A"

	class "A"
		-- Environment 'A2'
		print("Step 2", getfenv(1).DoJob, rawget(getfenv(1), "DoJob"))

		function AccessDoJob(self)
			print("Step 3", getfenv(1).DoJob, rawget(getfenv(1), "DoJob"))
		end
	endclass "A"

	obj = A()

	obj:AccessDoJob()

Here is the result :

	Step 1	function: 0x7fbe2a76cbb0	nil
	Step 2	function: 0x7fbe2a76cbb0	nil
	Step 3	function: 0x7fbe2a76cbb0	function: 0x7fbe2a76cbb0

We can see, the method can be accessed in both `A1` and `A2`, but it's not auto-cached. After the definition, the method will be auto-cached when we access it.


NameSpace quick access
----

In the `_G`, after `import "System"`, we still need using `System.Number` to get the **Number** struct, but in the definition environment, we can access the **System** and the **Number** directly.


	import "System"

	-- Output : System
	print(System)

	-- Output : nil
	print(Number)

	-- Output : System.Number
	print(System.Number)

	class "A"
		import "System"

		-- Output : System
		print(System)

		-- Output : System.Number
		print(Number)

		-- Output : System.Number
		print(System.Number)
	endclass "A"