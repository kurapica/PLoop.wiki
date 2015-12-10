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


`__Default__`
====

Used to set a default value for features like custom struct, enum, struct member, property.

* Target : struct, enum, member, property
* Inherited : false
* Allow Multiple : false
* Usage : `__Default__ ( value )`
* Example :
	* Set the default value for custom struct.

			import "System"

			__Default__ ( 1 )
			struct "NatureNumber" {
				function (value)
					assert(type(value) == "number", "%s must be number.")
					assert(value > 0, "%s must be greater than 0.")
					assert(math.floor(value) == value, "%s must integer.")
				end
			}

			class "A" { Age = NatureNumber }

			-- 1
			print( A().Age )

	* Set the default value for enum.

			import "System"

			__Default__ ( "male" )
			enum "Gender" {
				"male",
				"female",
			}

			class "A" { Gender = Gender }

			-- male
			print( A().Gender )

	* Set the default value for the member struct's member.

			import "System"

			struct "Pos" (function (_ENV)
				__Default__ ( 0 )
				x = Number

				__Default__ ( 0 )
				y = Number
			end)

			o = Pos()

			-- 0-0
			print(o.x .. "-" .. o.y)

	* Set the default value or default value factory for the property.

			import "System"

			class "A" {}

			__Default__ "Anonymous"
			A.Name = String

			-- Anonymous
			print( A().Name )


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


`__Event__`
====

Used to bind an event to the property.

* Target : property
* Inherited : false
* Allow Multiple : false
* Usage : `__Event__( event )`
* Example :

		import "System"

		class "A" {}

		__Event__ "OnPropertyChanged" 
		A.Name = String

		-- Equals to

		A.Name = { Type = String, Event = "OnPropertyChanged"}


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


`__Getter__`
====

Used to set the get mode of the property. 

* Target : property
* Inherited : false
* Allow Multiple : false
* Usage : `__Getter__( mode )` or `__Getter__ { Getter = mode }`
* Getter mode's value is a flag enum :

	namespace "System"

	__Default__( "Origin" )
	__Flags__()
	enum "Getter" {
		Origin = 0,    -- default get value
		"Clone",       -- clone when get value
		"DeepClone",   -- deep clone when get value
	}

* Example :

		import "System"

		class "A" {}

		-- Clone the set value and keep it as weak
		__Getter__( Getter.Clone )
		A.Info = Table

		local o = A{ Info = {} }

		-- table: 0x0066c250	table: 0x0066c2b0
		print(o.Info, o.Info)


`__Handler__`
====

Used to bind an handler(method name or function) to the property.

* Target : property
* Inherited : false
* Allow Multiple : false
* Usage : `__Handler__( 'method name' )` or `__Handler__( fund )`
* Example :
		import "System"

		class "A" {}

		__Handler__( print )
		A.Name = String

		-- Equals to

		A.Name = { Type = String, Handler = print}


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


`__Local__`
====

Used to mark the features like class, struct, interface, enum and method as local. You can make local features since the environment has a namespace settings.

* Target : class, interface, enum, struct, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Local__()`
* Example :

		import "System"

		namespace "Test"

		__Local__()
		class "A" {}

		class "B" {}

		-- A	Test.B
		print(A, B)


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


`__Optional__`
====

Whether the method or property is optional to be override.

* Target : property, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Optional__()`

Mark the properties and methods of the interface be optional, will do nothing when define classes that extend it. Only used with System.Reflector.IsOptionalMethod | System.Reflector.IsOptionalProperty to generate some information about the interface.

See more in [[Reflector system|reflector]].


`__Require__`
====

Whether the method or property is required to be override, or a member of a struct is required, or set the required class|interface for an interface.

* Target : property, method, member, interface
* Inherited : false
* Allow Multiple : false
* Usage : `__Require__()` or `__Require__( interface )`
* Example:
	* The `__Require__` attribute can be used on interface's property or method, so the class that extend it or it's child-interface must have definition of those features.

			import "System"

			-- Interface
			interface "IA" {}

			__Require__()
			IA.Name = {}

			__Require__()
			IA.Greet = function() end

			-- Error : A lack declaration of :
			--         IA - [Method]Greet [Property]Name
			class "A" { IA }


	* When used on a struct's member, the data must have the the member value to pass the struct's validation.

			import "System"

			struct "A" (function (_ENV)
				__Require__()
				Name = String
				Age = Number
			end)

			-- Error : Usage : A(Name, Age) - Name can't be nil.
			o = A()


	* When used on an interface, equals to use **require** keyword in the interface's definition, but the **require** can use string name of the features stored in the environment, the `__Require__` must use a real class or interface, or full path to the class or interface.

			import "System"

			class "A" { Name = String }

			__Require__( A )
			interface "IA" { }

			-- Error : Usage: extend (IA) : B should be sub-class of A.
			class "B" { IA }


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


`__Setter__`
====

Used to set the assign mode of the property. 

* Target : property
* Inherited : false
* Allow Multiple : false
* Usage : `__Setter__( mode )` or `__Setter__ { Setter = mode }`
* Assign mode's value is a flag enum :

	namespace "System"

	__Default__( "Assign" )
	__Flags__()
	enum "Setter" {
		Assign = 0,     -- set directly, default for property
		"Clone",        -- Clone struct or object of System.ICloneable
		"DeepClone",    -- Deep clone struct
		"Retain",       -- Dispose old object
		"Weak",         -- Weak value
	}

* Example :

		import "System"

		class "A" {}

		-- Clone the set value and keep it as weak
		__Setter__( Setter.DeepClone + Setter.Weak )
		A.Info = Table

		local info = {}

		local o = A()

		o.Info = info

		-- table: 0x00568b38	false
		print( o.Info, o.Info == info )

		collectgarbage()

		-- nil
		print(o.Info)


`__Static__`

====

Used to mark the property or method as static. 

* Target : property, method
* Inherited : false
* Allow Multiple : false
* Usage : `__Static__( )`
* Example :

		import "System"

		class "A" {}

		__Static__()
		A.Count = Number

		A.Count = A.Count + 100

		-- 100
		print(A.Count)



`__StructType__` & `__StructOrder__`
====

See [[PLoop Syntax|ploop_syntax]]


`__Synthesize__`
====

Used to generate property accessors automatically, `__Synthesize__` has a static property *NameCase*, it's value can be "Camel" (generate method like setName) or "Pascal" (generate method like SetName), default "Pascal".

* Target : property
* Inherited : false
* Allow Multiple : false
* Usage : `__Synthesize__()`
* Example :

		import "System"

		class "A" {}

		-- In one project, you only need to use it once.
		__Synthesize__.NameCase = "Camel"

		__Synthesize__()
		A.Name = String

		o = A()

		-- setName and getName is generated for property Name
		o:setName("Ann")

		-- Ann
		print(o.Name)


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