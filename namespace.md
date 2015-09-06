namespace & import
====

In an oop project, there may be hundred or thousand classes or other data types to work together, it's important to manage them in groups. The namespace system is bring in to store the classes and other features.

In the namespace system, we can access those features like classes, interfaces, structs with a path string.

A full path looks like **System.Forms.EditBox**, a combination of words separated by '.', in the example, **System**, **System.Forms** and **System.Forms.EditBox** are all namespaces, the namespace can be a pure namespace used only to contains other namespaces, but also can be classes, interfaces, structs or enums, only eums can't contains other namespaces.


import
----
The **import** function is used to store the target namespace into current environment, the paramter is a string that contains the full path of the target namespace, so we can share the classes and other features in many lua files(environments), and all the sub-namespace of the target namespace will be saved to the current environment too.

    import (name)

Here is the example :

	require "PLoop"          -- Load the PLoop, won't write it again in other examples

	print( System )          -- Output : System, the System can be accessed directly
	print( Object )          -- Output : nil

	import "System"          -- Short for import( "System" ), just want make it looks like a keyword

	print( System.Object )   -- Output : System.Object
	print( Object )          -- Output : System.Object

The **System** is a root namespace defined in the PLoop, some basic features are defined in the namespace, such like **System.Object**, could be used as the super class of other classes(Unlike other oop system, there is no default super class in **PLoop**).

And you can see, **Object** is a sub-namespace in **System**, we can access it just like a field in the **System**.


namespace
----
The **namespace** function is used to declare a default namespace for the current environment, so any classes, interfaces, structs and enums that defined after it, will be stored in the namespace as sub-namespaces.

	namespace ( name )

Here a simple example :

	namespace "MySpace.Example"  -- Decalre a new namespace for the current environment

	class "NewClass"             -- The class also be stored in current environment when defined.
	endclass "NewClass"

	print( NewClass )            -- Output : MySpace.Example.NewClass

The namespace system is used to share features like classes, if you don't declare a namespace for the environment, those features that defined later will be private.


sub-namespace
----
The enum, struct, class and interface are all namespaces, the namespace in their definition is themselves. 

	namespace "Test"

	class "A"
		class "B"
		endclass "B"
	endclass "A"

	print(A.B)		-- Output : Test.A.B

The class B is defined in class A's definition, so it's contained in namespace **Test.A**.

The enum can't have sub-namespace.
