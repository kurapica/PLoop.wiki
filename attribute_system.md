Here is a full list of the system attributes :

`__Abstract__`
====

Mark the class as abstract class, can't be used to create objects.

* Target : class
* Inherited : false
* Allow Multiple : false
* Usage : `__Abstract__ ()`
* Example : 

		import "System"

		__Abstract__()
		class "A" {}

		-- Error : The class is abstract, can't be used to create objects.
		o = A()


`__Arguments__`
====

See the detail in [[Overload system |overload]].


`__Attribute__`
====

The root attribute class, you shouldn't not use it.


`__AttributeUsage__`
====

Specifies the usage for attribute classes.

* Target : class
* Inherited : false
* Allow Multiple : false
* Usage : `__AttributeUsage__{ [AttributeTarget=System.AttributeTargets.All,] [Inherited=true,] [AllowMultiple=false,] [RunOnce=false,] [BeforeDefinition=false,] [Overridable=false] }`
* Field :
	* AttributeTarget - The attribute target type, default System.AttributeTargets.All
		* System.AttributeTargets.All - All features
		* System.AttributeTargets.Class - For class
		* System.AttributeTargets.Constructor - For class's constructor
		* System.AttributeTargets.Enum - For enum
		* System.AttributeTargets.Event - For class|interface's event
		* System.AttributeTargets.Interface - For interface
		* System.AttributeTargets.Method - For method
		* System.AttributeTargets.Property - For property
		* System.AttributeTargets.Struct - For struct
		* System.AttributeTargets.Member - For struct's member
		* System.AttributeTargets.NameSpace - For namespace
	* Inherited - Whether the attribute can be inherited by child-classes|interfaces. Default true
	* AllowMultiple - whether multiple instances of your attribute can exist on an element. default false
	* RunOnce - Whether the property only apply once, when the Inherited is false, and the RunOnce is true, the attribute will be disposed after apply operation
	* BeforeDefinition - Whether the ApplyAttribute method is running before the feature's definition, only works on class, interface and struct, default false.
	* Overridable - Whether the attribute can be override, default false.
* Example :

		import "System"

		__AttributeUsage__{AttributeTarget = AttributeTargets.Struct + AttributeTargets.Enum + AttributeTargets.Property + AttributeTargets.Member, Inherited = false, RunOnce = true}
		class "__Default__" (function(_ENV)
			inherit "__Attribute__"
		end)

`__Cache__`
====

Mark the class so its objects will cache any methods they accessed, mark the method so the objects will cache the method when they are created, if using on an interface, all object methods defined in it would be marked with `__Cache__` attribute .

* Target : class, interface, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Cache__( )` 
* Example :

		import "System"

		-- Example
		__Cache__()
		class "A" {}

		function A:Test()
		end

		o = A()

		-- nil
		print(rawget(o, "Test"))

		o:Test()

		-- function: 0x00043f70
		print(rawget(o, "Test"))



`__Delegate__`
====

Wrap the method/event call in a delegate function.

* Target : event, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Delegate__( func )` or `__Delegate__{ Delegate = func }`, func is the delegate function used to call the target method or event.
* Example :


		import "System"

		-- Example
		class "A" {}

		__Delegate__( pcall )
		function A:DoSafeJob()
			error("Ignored")
		end

		o = A()

		o:DoSafeJob()

		print("go on")



`__Final__`
====

Mark the class|interface can't be inherited, or method|property can't be overridden by child-classes.

* Target : class, interface, property, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Final__()`
* Example :

		import "System"

		class "A" {}

		__Final__()
		function A:Test()
		end

		class "B" { A }

		-- Error : B.Test is final, can't be overridden.
		function B:Test()
		end



`__Flags__`
====

Mark the enum type as flags type. So, the enum value can be combined with '+'.

* Target : enum
* Inherited : false
* Allow Multiple : false
* Usage : `__Flags__()`
* Example :

		import "System"

		__Flags__()
		enum "E" {
			"A",
			"B",
			"C"
		}

		-- 3
		print(E.A + E.B)


		-- B	A
		print(E( 3 ))


		-- true : 3 = 1 + 2
		print(Reflector.ValidateFlags(E.A, 3))


		-- false: 8 is not a valid enum value
		print(Reflector.ValidateFlags(E.A, 8))


`__InitTable__`
====

Used to mark the class can use init table like: obj = cls(...) { Age = 123 }. You must diff this from the init-table mechanism. The attribute only give the class a defined `__call` meta-method, so the object can receive a table of it's property settings.

* Target : class
* Inherited : false
* Allow Multiple : false
* Usage : `__InitTable__()`
* Example :

		import "System"

		__InitTable__() class "A" {
			Name = String,
			Age = Number
		}

		o = A() { Name = "Ann", Age = 123 }


`__NameSpace__`
====

Used to set the namespace to the target directly without changing the namespace of current environment.

* Target : class, interface, enum, struct
* Inherited : false
* Allow Multiple : false
* Usage : `__NameSpace__ "name"` or `__NameSpace__(namespace)`
* Example :

		import "System"

		__NameSpace__ "Test"
		class "A" {}

		__NameSpace__ ( A )
		class "B" {}

		-- Test.A.B
		print(B)


`__Sealed__`
====

Mark the feature to be sealed, and can't be re-defined again

* Target : class, interface, enum, struct
* Inherited : false
* Allow Multiple : false
* Usage : `__Sealed__()`
* Example :

		import "System"

		__Sealed__()
		class "A" {}

		-- The class is sealed, can't be re-defined.
		class "A"



`__StructType__` & `__StructOrder__`
====

See [[PLoop Syntax|ploop_syntax]]



`__Unique__`
====

Only one unique object can be created of the marked class. Normally used on the attribute classes to save memory cost.

* Target : Class
* Inherited : false
* Allow Multiple : false
* Usage : `__Unique__()`
* Example :

		import "System"

		__Unique__()
		class "A" {}

		-- true
		print(A() == A())
