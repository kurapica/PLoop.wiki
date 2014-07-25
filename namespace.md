namespace & import
====

In an oop project, there may be hundred or thousand classes or other data types to work together, it's important to manage them in groups. The namespace system is bring in to store the classes and other features.

In the namespace system, we can access those features like classes, interfaces, structs with a path string.

A full path looks like **System.Forms.EditBox**, a combination of words separated by '.', in the example, **System**, **System.Forms** and **System.Forms.EditBox** are all namespaces, the namespace can be a pure namespace used only to contains other namespaces, but also can be classes, interfaces, structs or enums, only eums can't contains other namespaces.


The **import** function is used to store the target namespace into current environment, the 1st paramter is a string that contains the full path of the target namespace, so we can share the classes and other features in many lua files(environments), the 2nd paramter is a boolean value, if true, then all the sub-namespace of the target namespace will be saved to the current environment too.

    import (name[, all])


If you already load the PLoop.lua, you can try some example :

	import "System"  -- Short for import( "System" ), just want make it looks like a keyword

	print( System )          -- Output : System
	print( System.Object )   -- Output : System.Object
	print( Object )          -- Output : nil

	import ( "System", true )

	print( Object )          -- Output : System.Object

The **System** is a root namespace defined in the PLoop.lua file, some basic features are defined in the namespace, such like **System.Object**, could be used as the super class of other classes(Unlike other oop system, there is no default super class in **PLoop**).

Also you can see, **Object** is a sub-namespace in **System**, we can access it just like a field in the **System**.

---

The **namespace** function is used to declare a default namespace for the current environment, so any classes, interfaces, structs and enums that defined after it, will be stored in the namespace as sub-namespaces.

	namespace ( name )

Here a simple example :

	namespace "MySpace.Example"  -- Decalre a new namespace for the current environment

	class "NewClass"             -- The class also be stored in current environment when defined.
	endclass "NewClass"

	print( NewClass )            -- Output : MySpace.Example.NewClass

The namespace system is used to share features like classes, if you don't declare a namespace for the environment, those features that defined later will be private.

In some condition, we want keep some features private, keep it out of the namespace, it's sadly we can't use **local** to mark classes or other features of PLoop, so an attribute 
namespace & import
====

In an oop project, there may be hundred or thousand classes or other data types to work together, it's important to manage them in groups. The namespace system is bring in to store the classes and other features.

In the namespace system, we can access those features like classes, interfaces, structs with a path string.

A full path looks like **System.Forms.EditBox**, a combination of words separated by '.', in the example, **System**, **System.Forms** and **System.Forms.EditBox** are all namespaces, the namespace can be a pure namespace used only to contains other namespaces, but also can be classes, interfaces, structs or enums, only eums can't contains other namespaces.


The **import** function is used to save the target namespace into current environment, the 1st paramter is a string that contains the full path of the target namespace, so we can share the classes and other features in many lua files(environments), the 2nd paramter is a boolean value, if true, then all the sub-namespace of the target namespace will be saved to the current environment too.

    import (name[, all])


If you already load the PLoop.lua, you can try some example :

	import "System"  -- Short for import( "System" ), just want make it looks like a keyword

	print( System )          -- Output : System
	print( System.Object )   -- Output : System.Object
	print( Object )          -- Output : nil

	import ( "System", true )

	print( Object )          -- Output : System.Object

The System is a root namespace defined in the PLoop.lua file, some basic features are defined in the namespace, such like **System.Object**, could be used as the super class of other classes(Unlike other oop system, there is no default super class, for lua, simple is good).

Also you can see, **Object** is a sub-namespace in **System**, we can access it just like a field in the **System**.

---

The **namespace** function is used to declare a default namespace for the current environment, so any classes, interfaces, structs and enums that defined after it, will be stored in the namespace as sub-namespaces.

	namespace ( name )

Here a simple example :

	namespace "MySpace.Example"  -- Decalre a new namespace for the current environment

	class "NewClass"             -- The class also be stored in current environment when defined.
	endclass "NewClass"

	print( NewClass )            -- Output : MySpace.Example.NewClass

The namespace system is used to share features like classes, if you don't declare a namespace for the environment, those features that defined later will be private.

Well, in some condition, we declared the namespace, and won't want to save some private features into it, sadly, the **local** keyword can't be used to mark features like classes. The attribute `System.__Locale__` is bring in to mark local features for class, interface, struct, enum and method, those marked features will be only used by the environment where they are defined.

So, here is a test :

	do
		-- make a standalone environment
		setfenv(1, setmetatable({}, { __index = _G }))

		namespace "MySpace.Example"

		import("System", true)

		-- Define non-local class
		class "NonLocalClass"
		endclass "NonLocalClass"

		-- Define a local class with the attribute
		__Local__()
		class "LocalClass"
		endclass "LocalClass"
	end

	import "MySpace.Example"

	-- Output : MySpace.Example.NonLocalClass
	print(Example.NonLocalClass)

	-- Output : nil
	print(Example.LocalClass)

**Attributes** are classes, so `__Local__()` is used to create an attribute object(btw. the `__Local__` is an unique class, so the same object will be returned every time, it's used to save memory cost), the created object will be used to mark the features defined next to it. 

There are many existed attributes used to provide specific settings. And you can create your own attribute classes as data descriptions and more. We'll see the system attributes at every part of the **PLoop** system.