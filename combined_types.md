Value Types
====

When assign a type for the property of member, it's value would be validated by that type :

* enum - the value should be the enum's key or value.
* interface - the value should be an object that extend the interface.
* class - the value should be an object of the class.
* struct - the value should pass the validation of the struct.

The value would be easily validated if it meet one of such conditions. We'll see two different conditions.


Combined Type
====

If the value could be several types, like class A and class B, we could define a new struct for it :
		
	import "System"

	class "A" {}
	class "B" {}

	struct "A_B" {
		function (value)
			assert(Reflector.ObjectIsClass(value, A) or Reflector.ObjectIsClass(value, B), "%s must be object of A or B")
		end
	}

To simplify such cases, the PLoop provide a way to create anonymous struct for multi-types just like :

	class "A" {}
	class "B" {}

	class "C" {
		AorB = A + B
	}

	o = C()

	-- Error : AorB must be value of A+B
	o.AorB = {}

Normally, the combined type are only used as property, member, argument types, so using anonymous struct would avoid to create many one-used variables in the environment, and the system would save the result, the same anonymous struct would be returned when you call the `A+B` for the next time. So you can leave the details to the system, just do what you need to do.


Child feature types
====

The value also could be a type of classes or interfaces. So we can use it as object factory or others. Also you can create a new struct type for it. But the system already give you an quick way :

	class "A" {}
	class "B" { A }

	class "C" {
		ObjFactory = -A
	}

	o = C()

	o.ObjFactory = B

`-A` means the *ObjFactory*'s value must be the child class of A(include A). You also can use it on interfaces.

The child feature types can also be used in the combined types like :

	- A + B
	- A + (-B)

Please notice that, things like `A - B` are not supported, it should be `A + (-B)`.