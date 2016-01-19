Attribute
====

The **Attributes** are all classes, when we declare an attribute for our features, an attribute object is created to do the job.

The **Attributes** are used to describe the features, and some system **Attributes** can be used to modify the behavior of those features.

An **Attribute** class must extended from `System.IAttribute`, the interface provide the basic mechanism to apply attributes to features.


Custom Attribute
----

In the previous chapters, we see many system attributes that used to alter feature's behaviors, like `__Arguments__` used to bring in overload system for methods and constructors, `__Flags__` used to mark the enum type as binary values.

For the custom attribute, you can't modify any features, the custom attributes are just used to provide information about those features.

Here is a struct type :

	struct "Person"
		ID = String
		Name = String
		Age = Number
	endstruct "Person"

We may want to bind it to a data table like **Person(GUID : VARCHAR2(36), UserName : VARCHAR2(30), Age : NUMBER(3, 0))**, it's simple to just write a **PersonManager** class to do jobs like get data, update data and etc. But if we have many data tables and many struct types, it's not clever to define many classes for each data table and its struct type, and if we know how to link the struct type and the data table, we can make one class to control all.

Let's re-define the **Person** struct :

	__DataTable__{ Name = "Person" }
	struct "Person"
		__DataField__{ Field = "GUID ", Type = "VARCHAR2(36)" }
		ID = String

		__DataField__{ Field = "UserName", Type = "VARCHAR2(30)" }
		Name = String

		__DataField__{ Field = "Age", Type = "NUMBER(3, 0)" }
		Age = Number
	endstruct "Person"

It's clear now, the **Person** struct is linked to **Person** data table, and the **ID** field is linked to **GUID** in the data table with the type **VARCHAR2(36)**.

Before show how to retrieve custom attribute from the struct and it's fields, let's focus on how to define a custom attribute.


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

You can't provide `__Arguments__` attribute on a class, or `__Flags__` on a struct. The rule is applied by using `System. __AttributeUsage__` attribute.

For the `__DataTable__` attribute, we can define it like :

	import "System"

	__AttributeUsage__{ AttributeTarget = AttributeTargets.Struct }
	class "__DataTable__" { IAttribute,
		Name = String,
	}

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

	import "System"

	__AttributeUsage__{ AttributeTarget = AttributeTargets.Member }
	class "__DataField__" { IAttribute,
		Name = String ,
		Type = String ,
	}


Retrieve Attribute
----

For now, we have `__DataTable__`, `__DataField__` attributes and `Person` struct. We'll see how to retrieve attribute objects from the struct and it's fields.

The `System.IAttribute` class has define several object methods(but it only works for classes itself) to check or retrieve attributes :

* **attrClass:GetNameSpaceAttribute**(target) - Get attribute object of the attrClass(IAttribute mean all) from the **target** namespace
* **attrClass:GetEnumAttribute**(target) - Get attribute object of the attrClass(IAttribute mean all) from the **target** enum
* **attrClass:GetStructAttribute**(target) - Get attribute object of the attrClass(IAttribute mean all) from the **target** struct
* **attrClass:GetClassAttribute**(target) - Get attribute object of the attrClass(IAttribute mean all) from the **target** class
* **attrClass:GetInterfaceAttribute**(target) - Get attribute object of the attrClass(IAttribute mean all) from the **target** interface
* **attrClass:GetMemberAttribute**(target, field) - Get attribute object of the attrClass(IAttribute mean all) from the **target** struct's **field**(string)
* **attrClass:GetEventAttribute**(target, event) - Get attribute object of the attrClass(IAttribute  mean all) from the **target** class|interface's **event**(string)
* **attrClass:GetMethodAttribute**(target, method) - Get attribute object of the attrClass(IAttribute mean all) from the **target** class|interface|struct's **method**(string)
* **attrClass:GetPropertyAttribute**(target, property) - Get attribute object of the attrClass(IAttribute mean all) from the **target** class|interface's **property**(string)

* **attrClass:IsNameSpaceAttributeDefined**(target) - Whether the **target** namespace has attribute of attrClass(IAttribute mean any)
* **attrClass:IsEnumAttributeDefined**(target) -  Whether the **target** enum has attribute of attrClass(IAttribute mean any)
* **attrClass:IsStructAttributeDefined**(target) - Whether the **target** struct has attribute of attrClass(IAttribute mean any)
* **attrClass:IsClassAttributeDefined**(target) - Whether the **target** class has attribute of attrClass(IAttribute mean any)
* **attrClass:IsInterfaceAttributeDefined**(target) - Whether the **target** interface has attribute of attrClass(IAttribute mean any)
* **attrClass:IsMemberAttributeDefined**(target, field) -  Whether the **target** struct's **field**(string) has attribute of attrClass(IAttribute mean any)
* **attrClass:IsEventAttributeDefined**(target, event) -  Whether the **target**'s **event**(string) has attribute of attrClass(IAttribute mean any)
* **attrClass:IsMethodAttributeDefined**(target, method) - Whether the **target** namespace has attribute of attrClass(IAttribute mean any)
* **attrClass:IsPropertyAttributeDefined**(target, property) - Whether the **target**'s **property**(string) has attribute of attrClass(IAttribute mean any)


Now, we can get the `__DataTable__` attribute from the struct :

	local attr = __DataTable__:GetStructAttribute( Person )

	-- Output : Person
	print(attr.Name)

And for the members :

	for _, member in System.Reflector.GetStructMembers(Person) do
		local attr = __DataField__:GetMemberAttribute( Person, member)

		-- Output :
		-- GUID 	VARCHAR2(36)
		-- UserName	VARCHAR2(30)
		-- Age	NUMBER(3, 0)
		print(attr.Field, attr.Type)
	end

The **System.Reflector** is an interface contains many useful functions to retrieve inner information of features, the **GetStructMembers** function is used to retrieve all member names of the struct. More about the **System.Reflector** will be discussed later.