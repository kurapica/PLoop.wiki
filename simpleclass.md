Simple Class
====

If we have a class and create its object with init-table, the init-table will only be used once, and that's a little waste.

If the class has no property and constructor, the system will know the class's object only need the methods, so the object has no diff with the init-table, those classes will be marked as the *Simple Class* :

* The class has no property.
* The class has no constructor.
* If the class has super class, the super class is simple class.
* If the class has extend interface, the interface has no property.

If a class is a simple class, we can create the object directly on the init-table :


		import "System"

		class "A" { TestA = function(self) end }
		class "B" { A, TestB = function(self) end }

		init = { Name = "Test" }

		o = B( init )

		-- B	true
		print( getmetatable(init), o == init)