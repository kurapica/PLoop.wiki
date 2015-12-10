How to make your custom attribute
====

Make sure you have read the [[Attribute system|attribute]] before this topic.

We have learn how to create information attribute for features, now we'll learn how to create the function attribute to modify features.


ApplyAttribute
====

To modify features, the attribute class should create it's own *ApplyAttribute* method, when the attribute is applied to the target feature, it would receive several parameters, it may change or return a new value to modify the target feature. We'll see how the system works for each type features.

The method's prototype:

		function ApplyAttribute(self, target, targetType, owner, name)
		end

Class, Interface, Struct, Enum
====

The parameters:

* target - the class|interface|struct|enum
* targetType - System.AttributeTargets.Class|System.AttributeTargets.Interface|System.AttributeTargets.Struct|System.AttributeTargets.Enum
* owner - nil
* name - nil

The method's return value is useless. Normally you can register the target to somewhere, or just do a part class|interface definition to change the class, you should avoid to modify the struct and enum type.

		import "System"

		-- Here we define a attribute to given the class a super class
		--
		-- The BeforeDefinition is set to true, so the class can't declare
		-- it's super class in its definition.
		--
		-- The RunOnce is set to true, so we don't want to keep the attribute
		-- in the target class.
		__AttributeUsage__{AttributeTarget = AttributeTargets.Class, Inherited = false, RunOnce = true, BeforeDefinition = true }
		class "__Super__" { __Attribute__ }

		__Super__.Super = Class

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

The 