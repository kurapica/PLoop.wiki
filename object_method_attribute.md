The attribute system is designed to be used in the feature's definition. In some conditions, assign the function directly to the objects are also definitions. If we can use the attribute system for the object methods, we may do jobs like :

		class "A" {}

		obj = A()

		__Delegate__(System.Threading.ThreadCall) -- Call the function as thread
		function obj:DoThreadTask()
			while true do
				Time.Delay(1)   -- Fake api to yield the thread and resume it after several times

				-- Do something
			end
		end

With the mechanism, We can wrap the function to another one, register the function to some system events, and etc.

But unlike the other attributes, the object method attribute are used during the run-time, to avoid the cost and the abuse, the object method attribute system is disabled unless the class declared with `System.__ObjectMethodAttributeEnabled__` attribute. The `__ObjectMethodAttributeEnabled__` attribute has an property _Inheritable_, if it's set to true, all child-classes will also enable the object method attribute system.

Here is a simple example for it :

	__ObjectMethodAttributeEnabled__{ Inheritable = true }
	class "A" {}

	class "B" { A }
	B.Name = { Type = String, Event = "OnNameChanged" }

	o = B()

	-- The object method attribute also support the event handler
	__Delegate__(print)
	o.OnNameChanged = o.OnNameChanged + function() end

	-- Raise the event
	-- function: 01035858	table: 01038128	Hello	nil	Name
	o.Name = "Hello"

	__Delegate__(print)
	function o:TestMethod()
	end

	-- Call the object method
	-- function: 0104BF40	table: 01054308	1	2	3
	o:TestMethod(1, 2, 3)


Define an attribute
----

To define a object method attribute is like to define an attribute for method, the diff is the _owner_ is the object not the object's class.


	import "System"
	import "System.Threading"

	__AttributeUsage__{AttributeTarget = AttributeTargets.ObjectMethod, RunOnce = true }
	class "__Iterator__" { IAttribute }

	-- target     : The function
	-- targetType : AttributeTargets.ObjectMethod
	-- owner      : the object
	-- name       : the function name
	function __Iterator__:ApplyAttribute(target, targetType, owner, name)
		return function(...) return Threading.Iterator(target), ... end
	end

	__ObjectMethodAttributeEnabled__()
	class "A" {}

	o = A{1, 2, 3, 4, 5, 6, 7}

	__Iterator__()
	function o:GetIterator()
		for _, v in ipairs(self) do
			coroutine.yield(v)
		end
	end

	-- Print the list
	for v in o:GetIterator() do
		print(v)
	end



