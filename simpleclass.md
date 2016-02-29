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


`__SimpleClass__`
====

In some condition, we may require the class worked like a simple class, but the class would have constructor and property settings.

Take a look at a *List* class which has constructors and a _Count_ property, its object may be created like `obj = List{ 1, 2, 3, 4, 5, ... }`, if the table contains thousands or ten thousands elements, copy from init-table to the object would be a real pain. 

Since the elements in the init-table has no conflict with the *List*'s property(All number index), and the *List* is sure about it's constructors will do well with those datas, so the *List* can mark itself with the `__SimpleClass__` attribute.

If a class is marked with `__SimpleClass__`, the system would check if the init-table has no fields of the class's properties, no fields of the class's methods(or the value is also a function), the system would wrap the init-table as the class's object.

Since the init-table is used as the object, there will be no arguments that passed to the constructor, so if your class has several constructors, make sure there is a zero-argument constructor can be used for the object.