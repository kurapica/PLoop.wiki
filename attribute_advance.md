How to make your custom attribute
====

Make sure you have read the [[Attribute system|attribute]] before this topic.

We have learn how to create information attribute for features, now we'll learn how to create the function attribute to modify features.


ApplyAttribute
====

To modify features, the attribute class should create it's own *ApplyAttribute* method, when the attribute is applied to the target feature, it would receive several parameters, if the target feature is method or constructor, the function's return value(if existed) will be used as real method or constructor. 

We'll see how the system works for each type features.

The method's prototype:

		function ApplyAttribute(self, target, targetType, owner, name)
		end

Class, Interface, Struct, Enum, NameSpace
====

The parameters:

* target - the class|interface|struct|enum|namespace
* targetType - System.AttributeTargets.Class|System.AttributeTargets.Interface|System.AttributeTargets.Struct|System.AttributeTargets.Enum|System.AttributeTargets.NameSpace
* owner - nil
* name - nil

Normally you can register the target to somewhere, or just do a part class|interface definition to change the class, you should avoid to modify the struct and enum type.

		import "System"

		-- Here we define a attribute to given the class a super class
		--
		-- The BeforeDefinition is set to true, so the class can't declare
		-- it's super class in its definition.
		--
		-- The RunOnce is set to true, so we don't want to keep the attribute
		-- in the target class.
		__AttributeUsage__{AttributeTarget = AttributeTargets.Class, Inherited = false, RunOnce = true, BeforeDefinition = true }
		class "__Super__" { __Attribute__,
			-- Property
			Super = Class,
		}

		function __Super__:ApplyAttribute(target, targetType)
			class ( target ) { self.Super }
		end

		-- Test
		class "A" {}
		class "B" {}

		-- C is inherited from A, can't inherit another class.
		__Super__{ Super = A }
		class "C" { B }



Method, Constructor
====

The parameters:

* target - the method|constructor function
* targetType - System.AttributeTargets.Method|System.AttributeTargets.Constructor
* owner - the class|interface|struct that own the target
* name - the method's name|"Constructor"

You can return a new function as the real method|constructor, the `__Arguments__` attribute use this to create the whole overload system.

		import "System"

		-- Define __SafeCall__
		__AttributeUsage__{AttributeTarget = AttributeTargets.Method, Inherited = false, RunOnce = true }
		class "__SafeCall__" { __Attribute__ }

		local function safeCall(owner, name, func, ...)
			local ok, msg = pcall(func, ...)

			if not ok then print(("[%s] Call [%s] failed : %s"):format(tostring(owner), name, msg:match("%d+:%s*(.-)$"))) end
		end

		function __SafeCall__:ApplyAttribute(target, targetType, owner, name)
			return function (...) safeCall(owner, name, target, ...) end
		end

		-- Example
		class "A" {}

		__SafeCall__()
		function A:Test()
			error("Something wrong")
		end

		o = A()

		-- [A] Call [Test] failed : Something wrong
		o:Test()


Property, Member
====

The parameters:

* target - the property|struct member's definition table
* targetType - System.AttributeTargets.Property|System.AttributeTargets.Member
* owner - the class|interface|struct that own the target
* name - the property|member's name

You can add or change the property's _type_, _default_, _event_, _handler_,_field_ and others settings, or modify the struct member's _type_, _default_, _require_ settings.

		import "System"

		-- Define __NoType__, so when not in debug mode, the property's type can be ignored
		__AttributeUsage__{AttributeTarget = AttributeTargets.Property, Inherited = false, RunOnce = true }
		class "__NoType__" { __Attribute__,
			-- Static Property
			Debug = { Type = Boolean, Static = true }
		}

		function __NoType__:ApplyAttribute(target, targetType, owner, name)
			if not __NoType__.Debug then
				for k in pairs(target) do
					-- Since the type is case ignored
					if type(k) == "string" and k:lower() == "type" then
						target[k] = nil
					end
				end
			end
		end

		-- Example
		class "A" {}

		__NoType__()
		A.Prop = String

		-- nil
		print(Reflector.GetPropertyType(A, "Prop"))

		__NoType__.Debug = true

		__NoType__()
		A.Prop = String

		-- System.String
		print(Reflector.GetPropertyType(A, "Prop"))


Event
====

The parameters:

* target - the event's name
* targetType - System.AttributeTargets.Event
* owner - the event's owner
* name - the event's name

For some reason, this is now only used by `__Delegate__` attribute. Maybe released later.