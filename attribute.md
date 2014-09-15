Attribute
====

The **Attributes** are all classes, when we declare an attribute for our features, an attribute object is created to do the job.

The **Attributes** are used to describe the features, and some system **Attributes** can be used to modify the behavior of those features.

An **Attribute** class must inherited from `System.__Attribute__`, the class provide the basic mechanism to apply attributes to features.


Custom Attribute
----

In the previous chapters, I show many system attributes that used to alter features' behaviors, like `__Arguments__` used to bring in overload system for methods and constructors, `__Flags__` used to mark the enum type as binary values.

For custom attribute, you can't modify any features, the custom attributes are just used to provide information about those features.

Here is a struct type :

	struct "Person"
		ID = Number
		Name = String
		Age = Number
	endstruct "Person"

We may want to bind it to a data table like **Person(GUID : VARCHAR2(36), UserName : VARCHAR2(30), Age : NUMBER(3, 0))**, it's simple to just write a **PersonManager** class to do jobs like get data, update data and etc. But if we have many data tables and many struct types, it's not clever to define many classes for each data table and its struct type, and if we know how to link the struct type and the data table, we can make one class to control all.

Let's re-define the **Person** struct :

	__DataTable__{ Name = "Person" }
	struct "Person"
		__DataField__{ Field = "GUID ", Type = "VARCHAR2(36)" }
		ID = Number

		__DataField__{ Field = "UserName", Type = "VARCHAR2(30)" }
		Name = String

		__DataField__{ Field = "Age", Type = "NUMBER(3, 0)" }
		Age = Number
	endstruct "Person"

It's very clear now, the **Person** struct is linked to **Person** data table, and the **ID** field is linked to **GUID** in the data table with the type **VARCHAR2(36)**.

I'll show how to retrieve custom attribute from the struct and it's fields, first let's focus on how to define a custom attribute.


Name
----

You may notice, all attribute classes used before are started with `__` and end with `__`, it's not required, it's used to make sure those attribute classes look different from simple function calls.

Here take an example :

	__Cache__()
	class "A"
	endclass "A"

	Cache()
	class "B"
	endclass "B"

We can directly say the class **A** has an attribute `__Cache__`, but for class **B**, the `Cache()` looks just like a normal function call. In some editor like sublime-text, we can make the different more clearly with some color schema settings.


Attribute Usage
----

You can't provide `__Arguments__` attribute on a class, or `__Flags__` on a struct. And for the `__DataTable__` attribute, we can define it like :

	__AttributeUsage__{ AttributeTarget = AttributeTargets.Struct }
	class "__DataTable__"
		import "System"
		inherit "__Attribute__"

		property "Name" { Type = String }
	endclass "__DataTable__"

The `__AttributeUsage__` attribute is used to describe the usage of other attributes.It's `AttributeTarget` property is used to mark which type of features that the attribute can be applied on. The property's type is **System.AttributeTargets** which defined like :

	__Flags__()
	enum "AttributeTargets" {
		All = 0,
		Class,
		Constructor,
		Enum,
		Event,
		Interface,
		Method,
		Property,
		Struct,
		Member,
		NameSpace,
	} 

Those means :

* AttributeTargets.All - The attribute works for all features.
* AttributeTargets.Class - The attribute works for class.
* AttributeTargets.Constructor - The attribute works for class & struct's constructor(Only used for system attribute).
* AttributeTargets.Enum - The attribute works for enum.
* AttributeTargets.Event - The attribute works for class & interface's event.
* AttributeTargets.Interface - The attribute works for interface.
* AttributeTargets.Method - The attribute works for class, interface & struct's method.
* AttributeTargets.Property - The attribute works for class & interface's property.
* AttributeTargets.Struct - The attribute works for struct.
* AttributeTargets.Member- The attribute works for struct's member.
* AttributeTargets.NameSpace - The attribute works for pure namespace(that's not class, enum, struct & interface).

ALso, you can use `AttributeTargets.Interface + AttributeTargets.Class` to mark the attribute works for both interface & class.

Now, we can define the `__DataField__` :

	__AttributeUsage__{ AttributeTarget = AttributeTargets.Member }
	class "__DataField__"
		import "System"
		inherit "__Attribute__"

		property "Name" { Type = String }
		property "Type" { Type = String }
	endclass "__DataField__"


Retrieve Attribute
----

For now, we have `__DataTable__`, `__DataField__` attributes and `Person` struct. We'll see how to retrieve attribute objects from the struct and it's fields.

The `__Attribute__` class has several class methods to check or retrieve attributes :

* **_GetNameSpaceAttribute**(target[, type]) - Get attribute object of the type(nil mean all) from the **target** namespace
* **_GetEnumAttribute**(target[, type]) - Get attribute object of the type(nil mean all) from the **target** enum
* **_GetStructAttribute**(target[, type]) - Get attribute object of the type(nil mean all) from the **target** struct
* **_GetClassAttribute**(target[, type]) - Get attribute object of the type(nil mean all) from the **target** class
* **_GetInterfaceAttribute**(target[, type]) - Get attribute object of the type(nil mean all) from the **target** interface
* **_GetMemberAttribute**(target, field[, type]) - Get attribute object of the type(nil mean all) from the **target** struct's **field**(string)
* **_GetEventAttribute**(target, event[, type]) - Get attribute object of the type(nil mean all) from the **target** class|interface's **event**(string)
* **_GetMethodAttribute**(target, method[, type]) - Get attribute object of the type(nil mean all) from the **target** class|interface|struct's **method**(string)
* **_GetPropertyAttribute**(target, property[, type]) - Get attribute object of the type(nil mean all) from the **target** class|interface's **property**(string)

* **_IsNameSpaceAttributeDefined**(target[, type]) - Whether the **target** namespace has attribute of type(nil mean any)
* **_IsEnumAttributeDefined**(target[, type]) -  Whether the **target** enumhas attribute of type(nil mean any)
* **_IsStructAttributeDefined**(target[, type]) - Whether the **target** struct has attribute of type(nil mean any)
* **_IsClassAttributeDefined**(target[, type]) - Whether the **target** class has attribute of type(nil mean any)
* **_IsInterfaceAttributeDefined**(target[, type]) - Whether the **target** interface has attribute of type(nil mean any)
* **_IsMemberAttributeDefined**(target, field[, type]) -  Whether the **target** struct's **field**(string) has attribute of type(nil mean any)
* **_IsEventAttributeDefined**(target, event[, type]) -  Whether the **target**'s **event**(string) has attribute of type(nil mean any)
* **_IsMethodAttributeDefined**(target, method[, type]) - Whether the **target** namespace has attribute of type(nil mean any)
* **_IsPropertyAttributeDefined**(target, property[, type]) - Whether the **target**'s **property**(string) has attribute of type(nil mean any)


Now, we can get the `__DataTable__` attribute from the struct :

	local attr = __Attribute__._GetStructAttribute( Person, __DataTable__ )

	-- Output : Person
	print(attr.Name)

And for the members :

	for _, member in ipairs( System.Reflector.GetStructMembers(Person) ) do
		local attr = __Attribute__._GetMemberAttribute( Person, member, __DataField__ )

		-- Output :
		-- GUID 	VARCHAR2(36)
		-- UserName	VARCHAR2(30)
		-- Age	NUMBER(3, 0)
		print(attr.Field, attr.Type)
	end

The **System.Reflector** is an interface contains many useful functions to retrieve inner information of features, the **GetStructMembers** function is used to retrieve all member names of the struct. More about the **System.Reflector** will be discussed later.


Normal Custom Attribute
----

There are some rules you should follow to create custom attributes easily.

* Using Properties to store information.
* No Constructor.
* Only create attribute object with init-table format `__Attr__{ prop1 = value1, prop2 = value2 }`

Normally, the custom attributes are only used to store information about the target features, it's just enough that only defining custom attributes.

Also you can move to [[Custom Attribute Advance|attribute_advance]] to find more about the custom attributes.