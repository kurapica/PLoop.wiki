Auto anonymous class for interface
====

In some condition, the property or argument only accept an interface's object, so we need to create a class extend the interface, then create the object of the class, since the object can override the methods and properties value that the class should provide, we don't really care how the class is defined.

So, here is an example :

		import "System"

		interface "IAction" (function(_ENV)
			__Require__()
			function InitJob(self) end

			__Require__()
			function DoJob(self) end

			__Require__()
			function FinishJob(self) end
		end)

		action = IAction {
			InitJob = function(self) self.Step = 0 end,
			DoJob = function (self) for i = 1, 100 do self.Step = self.Step + 1 end	end,
			FinishJob = function (self) print(self.Step) end
		}


Here we define a interface _IAction_, then, we created an object like use the _IAction_ with a init-table. The interface can't create an object, the true step to create the action object is like :

		action = class { IAction } {
			InitJob = function(self) self.Step = 0 end,
			DoJob = function (self) for i = 1, 100 do self.Step = self.Step + 1 end	end,
			FinishJob = function (self) print(self.Step) end
		}

The interface will create the anonymous class by itself, and one interface will have only one auto-created anonymous class, so we won't need to create too many anonymous class by ourselves, the auto-created anonymous class won't define any feature for the interface, so the object should provide those methods by itself.


One-required method interface
====

Normally, use the interface to create an object need a init-table, but if the interface has and only has one required methods, we can only provide a function to the interface to create the object :


		import "System"

		interface "IAction" (function(_ENV)
			__Require__()
			function DoJob(self) end
		end)

		action = IAction ( function(self) end )

		action:DoJob()

Also you can use lambda expression ：

		import "System"

		interface "IAction" (function(_ENV)
			__Require__()
			function DoJob(self) end
		end)

		action = IAction[[s=>print("Job done")]]

		-- Job done
		action:DoJob()
