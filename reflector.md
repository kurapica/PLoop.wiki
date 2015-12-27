System.Reflector
====

_System.Reflector_ is a final interface, it can't be extended by others, so it's only be used as a function lib. It contains many functions to retrieve information about defined features :

BeginDefinition(unknown)
----

Begin the definition of target namespace, stop cache refresh

_Param_:
	* unknown :  

_Return_:

BlockEvent(object, unknown)
----

Block event for object

_Param_:
	* object :  
	* unknown :  

_Return_:

_Usage_:

		System.Reflector.BlockEvent(obj, "OnClick", "OnEnter")


Clone(obj, [deep])
----

Clone the object if possible

_Param_:
	* obj :  
	* deep :  (boolean)(optional)

_Return_:
	*  (object)

EndDefinition(unknown)
----

End the definition of target namespace, refresh the cache

_Param_:
	* unknown :  

_Return_:

FireObjectEvent(object, event, unknown)
----

Fire an object's event, to trigger the object's event handlers

_Param_:
	* object :  
	* event :  
	* unknown :  

_Return_:

GetAllEvents(unknown, [result])
----

Get all the events of the class

_Param_:
	* unknown :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetAllEvents(System.Object) do print(name) end


GetAllExtendInterfaces(object, [result])
----

Get all the extend interfaces of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for _, IF in System.Reflector.GetAllExtendInterfaces(System.Object) do print(IF) end


GetAllMethods(object, [result])
----

Get all the methods of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetAllMethods(System.Object) do print(name) end


GetAllProperties(object, [result])
----

Get all the properties of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetAllProperties(System.Object) do print(name) end


GetCurrentNameSpace([env, rawOnly])
----

Get the namespace used by the environment

_Param_:
	* env :  (table)(optional)
	* rawOnly :  (boolean)(optional)

_Return_:
	*  (namespace)

GetDefaultValue(ns, [part])
----

Get the default value of the target['s part]

_Param_:
	* ns :  
	* part :  (optional)

_Return_:
	*  (object)

GetDocument(owner, [name, targetType])
----

Get the document

_Param_:
	* owner :  
	* name :  (optional)
	* targetType :  (System.AttributeTargets)(optional)

_Return_:
	*  (string)

GetEnums(enum, [result])
----

Get the enumeration keys of the enum

_Param_:
	* enum :  (enum)
	* result :  (optional)

_Return_:
	*  

_Usage_:

		System.Reflector.GetEnums(System.AttributeTargets)


GetEvents(unknown, [result])
----

Get the events of the class|interface

_Param_:
	* unknown :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetEvents(System.Object) do print(name) end


GetExtendInterfaces(object, [result])
----

Get the extend interfaces of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for i, interface in System.Reflector.GetExtendInterfaces(System.Object) do print(interface) end


GetMethods(object, [result])
----

Get the methods of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetMethods(System.Object) do print(name) end


GetNameSpaceForName(name)
----

Get the namespace by the name

_Param_:
	* name :  (string)

_Return_:
	*  (namespace)

_Usage_:

		ns = System.Reflector.GetNameSpaceForName("System")


GetNameSpaceFullName(namespace)
----

Get the full name of the namespace

_Param_:
	* namespace :  

_Return_:
	*  (string)

_Usage_:

		path = System.Reflector.GetNameSpaceFullName(System.Object)


GetNameSpaceName(namespace)
----

Get the name of the namespace

_Param_:
	* namespace :  

_Return_:
	*  (string)

_Usage_:

		System.Reflector.GetNameSpaceName(System.Object)


GetNameSpaceType(name)
----

Get the type of the namespace

_Param_:
	* name :  (namespace|string)

_Return_:
	*  (string)

_Usage_:

		type = System.Reflector.GetNameSpaceType("System.Object")


GetObjectClass(object)
----

Get the class type of the object

_Param_:
	* object :  

_Return_:
	*  (class)

_Usage_:

		System.Reflector.GetObjectClass(obj)


GetProperties(object, [result])
----

Get the properties of the class|interface

_Param_:
	* object :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name in System.Reflector.GetProperties(System.Object) do print(name) end


GetPropertyType(owner, name)
----

Get the property type of the property

_Param_:
	* owner :  (class|interface)
	* name :  (string)

_Return_:
	*  (System.Type)

_Usage_:

		System.Reflector.GetPropertyType(System.Object, "Name")


GetStructArrayElement(struct)
----

Get the array element types of the struct

_Param_:
	* struct :  (struct)

_Return_:
	*  (System.Type)

GetStructMember(struct, member)
----

Get the member's type of the struct

_Param_:
	* struct :  (struct)
	* member :  (string)

_Return_:
	*  (System.Type)
	*  (System.Any)
	*  (System.Boolean)

_Usage_:

		System.Reflector.GetStructMember(Position, "x")


GetStructMembers(struct, [result])
----

Get the parts of the struct type

_Param_:
	* struct :  (struct)
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for _, member in System.Reflector.GetStructMembers(Position) do print(member) end


GetStructType(struct)
----

Get the type of the struct type

_Param_:
	* struct :  (struct)

_Return_:
	*  (string)

GetSubNamespace(namespace, [result])
----

Get the sub namespace of the namespace

_Param_:
	* namespace :  
	* result :  (optional)

_Return_:
	*  

_Usage_:

		for name, ns in System.Reflector.GetSubNamespace(System) do print(name) end


GetSuperClass(class)
----

Get the superclass of the class

_Param_:
	* class :  

_Return_:
	*  (class)

_Usage_:

		System.Reflector.GetSuperClass(System.Object)


GetValidatedValue(oType, value)
----

Get validated value for the type

_Param_:
	* oType :  
	* value :  

_Return_:
	*  

HasEvent(owner, event)
----

Check if the class|interface has that event

_Param_:
	* owner :  (class|interface)
	* event :  (string)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.HasEvent(Addon, "OnEvent")


HasProperty(owner, name)
----

whether the property is existed

_Param_:
	* owner :  (class|interface)
	* name :  (string)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.HasProperty(System.Object, "Name")


HasStructMember(struct, member)
----

Whether the struct has the query member

_Param_:
	* struct :  (struct)
	* member :  (string)

_Return_:
	*  (boolean)

IsAbstractClass(class)
----

Whether the class is an abstract class

_Param_:
	* class :  (class)

_Return_:
	*  (boolean)

IsAutoCache(object, [name])
----

Whether the class|interface|method is auto-cached

_Param_:
	* object :  
	* name :  (string)(optional)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsAutoCache(System.Object)


IsCallable(obj)
----

Whether the object is callable(function or table with __call meta-method)

_Param_:
	* obj :  

_Return_:
	*  

IsClass(object)
----

Check if the namespace is a class

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsClass(System.Object)


IsEnum(object)
----

Check if the namespace is an enum

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsEnum(System.Object)


IsEqual(obj1, obj2)
----

Whether the two objects are objects with same settings

_Param_:
	* obj1 :  
	* obj2 :  

_Return_:
	*  (boolean)

IsEventBlocked(object, event)
----

Whether the event is blocked for object

_Param_:
	* object :  
	* event :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsEventBlocked(obj, "OnClick")


IsExtendedInterface(object, interface)
----

Check if the class|interface is extended from the interface

_Param_:
	* object :  (interface|class)
	* interface :  (interface)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsExtendedInterface(UIObject, IFSocket)


IsFinal(object, [name])
----

Check if the class|interface is final

_Param_:
	* object :  
	* name :  (optional)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsFinal(System.Object)


IsFlagsEnum(object)
----

Whether the enum is flags or not

_Param_:
	* object :  (enum)

_Return_:
	* boolean :  

_Usage_:

		System.Reflector.IsFlagsEnum(System.AttributeTargets)


IsInterface(object)
----

Check if the namespace is an interface

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsInterface(System.IFSocket)


IsNameSpace(object)
----

Check if the object is a NameSpace

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsNameSpace(System.Object)


IsOptionalMethod(owner, name)
----

Whether the method is optional to be overwrited

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsOptionalProperty(owner, name)
----

Whether the property is optional to be overwrited

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsPropertyReadable(owner, name)
----

whether the property is readable

_Param_:
	* owner :  (class|interface)
	* name :  (string)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsPropertyReadable(System.Object, "Name")


IsPropertyWritable(owner, name)
----

whether the property is writable

_Param_:
	* owner :  (class|interface)
	* name :  (string)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsPropertyWritable(System.Object, "Name")


IsRequiredMember(struct, member)
----

Whether the member of the struct is required.

_Param_:
	* struct :  (struct)
	* member :  (string)

_Return_:
	*  (boolean)

IsRequiredMethod(owner, name)
----

Whether the method is required to be overwrited

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsRequiredProperty(owner, name)
----

Whether the property is required to be overwrited

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsSealed(object)
----

Check if the feature is sealed, can't be re-defined

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsSealed(System.Object)


IsStaticMethod(owner, name)
----

Whether the method is static

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsStaticProperty(owner, name)
----

Whether the property is static

_Param_:
	* owner :  (interface)
	* name :  (string)

_Return_:
	*  (boolean)

IsStruct(object)
----

Check if the namespace is a struct

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsStruct(System.Object)


IsSuperClass(class, superclass)
----

Check if this class is inherited from the target class

_Param_:
	* class :  (class)
	* superclass :  (class)

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsSuperClass(UIObject, Object)


IsUniqueClass(object)
----

Check if the class is unique, can only have one object

_Param_:
	* object :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.IsUniqueClass(System.Object)


ObjectIsClass(object, class)
----

Check if this object is an instance of the class

_Param_:
	* object :  
	* class :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.ObjectIsClass(obj, Object)


ObjectIsInterface(object, interface)
----

Check if this object is an instance of the interface

_Param_:
	* object :  
	* interface :  

_Return_:
	*  (boolean)

_Usage_:

		System.Reflector.ObjectIsInterface(obj, IFSocket)


SetCurrentNameSpace(ns, [env])
----

set the namespace used by the environment

_Param_:
	* ns :  (namespace|string|nil)
	* env :  (table)(optional)

_Return_:

ThreadCall(func, unknown)
----

Call the function in a thread from the thread pool of the system

_Param_:
	* func :  
	* unknown :  

_Return_:
	*  

UnBlockEvent(object, unknown)
----

Un-Block event for object

_Param_:
	* object :  
	* unknown :  

_Return_:

_Usage_:

		System.Reflector.UnBlockEvent(obj, "OnClick", "OnEnter")


Validate(oType, value, name, prefix, stacklevel)
----

Validating the value to the given type.

_Param_:
	* oType :  
	* value :  
	* name :  
	* prefix :  
	* stacklevel :  

_Return_:
	*  

_Usage_:

		System.Reflector.Validate(System.String+nil, "Test")


ValidateFlags(checkValue, targetValue)
----

Whether the value is contains on the target value

_Param_:
	* checkValue :  (number)
	* targetValue :  (number)

_Return_:
	*  (boolean)