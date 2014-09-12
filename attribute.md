Attribute
====

First of all, the **Attributes** are all classes, when we declare an attribute for our features, an attribute object is created to do the job.

The **Attributes** are used to describe the features, and some system **Attributes** can be used to modify the behavior of those features.

An **Attribute** class must inherited from `System.__Attribute__`, the class provide the basic mechanism to apply attributes to features.


Define a Custom Attribute
----

You may notice, all attribute classes used before are started with `__` and end with `__`, it's not required, it's used to make sure those attribute classes look different from simple function calls.

	__Cache__()
	class "A"
	endclass "A"

	Cache()
	class "B"
	endclass "B"

We can directly say the class **A** has an attribute `__Cache__`, but for class **B**, the `Cache()` looks just like a normal function call. In some editor like sublime-text, we can make the different more clearly with some color schema settings.

***

