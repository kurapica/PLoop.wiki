# Prototype Lua Object-Oriented Program System

## Prototype.lua

### Prototype

* [[System.Prototype|system_prototype]] 					used to get prototype informations
* [[System.Attribute|system_attribute]] 					used to get attribute informations
* [[System.Environment|system_environment]] 					used to get environment informations
* [[System.Namespace|system_namespace]] 					used to get namespace informations
* [[System.Enum|system_enum]] 						used to get enum informations
* [[System.Struct|system_struct]] 						used to get struct informations
* [[System.Member|system_member]] 						used to get member informations
* [[System.Interface|system_interface]] 					used to get interface informations
* [[System.Class|system_class]] 						used to get class informations
* [[System.Event|system_event]] 						used to get event informations
* [[System.Property|system_property]] 					used to get property informations
* [[System.Platform|system_platform]] 					used to get platform settings

### Attribute

* [[System.__Abstract__|system___abstract__]] 				used to set a class, a method or a feature(like event, property) as abstract
* [[System.__AnonymousClass__|system___anonymousclass__]] 			used to make an interface so it should have anonymous class, so the interface can be used to generate objects
* [[System.__AutoIndex__|system___autoindex__]] 				used to generate an auto-index enumeration
* [[System.__Arguments__|system___arguments__]] 				used to build the overload and validation system for methods or functions
* [[System.__Base__|system___base__]] 					used to set a base struct type to the target struct type
* [[System.__Default__|system___default__]] 					used to set the default value of an enum or a custom struct type
* [[System.__Delegate__|system___delegate__]] 				used to wrap the target function within the given function like pcall
* [[System.__EventChangeHandler__|system___eventchangehandler__]] 		used to set the event change handler for an event
* [[System.__Final__|system___final__]] 					used to set a class, an interface, a method or a feature as final
* [[System.__Flags__|system___flags__]] 					used to set the enum as a flags enumeration
* [[System.__Get__|system___get__]] 						used to modify the property's get behaviors, like deep clone
* [[System.__Indexer__|system___indexer__]] 					used to set a property as indexer property that would be used as `obj.Items[index] = value`
* [[System.__NoNilValue__|system___nonilvalue__]] 				used to mark a class's objects, so access non-existent value from them is denied
* [[System.__NoRawSet__|system___norawset__]] 				used to mark a class's objects, so set value to their non-existent fields is denied
* [[System.__SuperObject__|system___superobject__]] 				used to mark a class or interface, so whether they use super object style like `super[self]:xxx()`
* [[System.__ObjFuncAttr__|system___objfuncattr__]] 				used to mark a class's objects, so functions that be assigned on them will be modified by the attribute system
* [[System.__ObjectSource__|system___objectsource__]] 			with it the class ojbect will save the source where it's created
* [[System.__Require__|system___require__]] 					used to mark an interface's require class
* [[System.__Sealed__|system___sealed__]] 					used to seal enum, struct, interface and class, so they can't be re-defined
* [[System.__Set__|system___set__]] 						used to modify the property's set behaviors
* [[System.__SingleVer__|system___singlever__]] 				used to mark a class as single version class, so old object will receive re-defined class's new features
* [[System.__Static__|system___static__]] 					used to mark the method or feature as static, so it only be used by the type itself
* [[System.__Super__|system___super__]] 					used to set the target class's super class
* [[System.__Template__|system___template__]] 				make the target struct, interface or class as a template

### Enum

* [[System.AttributeTargets|system_attributetargets]] 			contains the attribute target types
* [[System.AttributePriority|system_attributepriority]] 			contains the common attribute priorities
* [[System.PropertySet|system_propertyset]] 					contains the property set behaviors
* [[System.PropertyGet|system_propertyget]] 					contains the property get behaviors
* [[System.StructCategory|system_structcategory]] 				contains the struct category

### Struct

* [[System.Any|system_any]] 							represents any value
* [[System.Boolean|system_boolean]] 						represents boolean value
* [[System.String|system_string]] 						represents string value
* [[System.Number|system_number]] 						represents number value
* [[System.Function|system_function]] 					represents function value
* [[System.Table|system_table]] 						represents table value
* [[System.Userdata|system_userdata]] 					represents userdata value
* [[System.Thread|system_thread]] 						represents thread value
* [[System.AnyBool|system_anybool]] 						represents anybool value
* [[System.NEString|system_nestring]] 					represents nestring value
* [[System.RawTable|system_rawtable]] 					represents rawtable value
* [[System.Integer|system_integer]] 						represents integer value
* [[System.NaturalNumber|system_naturalnumber]] 				represents natural number value
* [[System.NegativeInteger|system_negativeinteger]] 				represents negative interger value
* [[System.NamespaceType|system_namespacetype]] 				represents namespace type
* [[System.EnumType|system_enumtype]] 					represents enum type
* [[System.StructType|system_structtype]] 					represents struct type
* [[System.InterfaceType|system_interfacetype]] 				represents interface type
* [[System.ClassType|system_classtype]] 					represents class type
* [[System.AnyType|system_anytype]] 						represents any validation type
* [[System.Lambda|system_lambda]] 						represents lambda value
* [[System.Callable|system_callable]] 					represents callable value, like function, callable objecct, lambda
* [[System.Variable|system_variable]] 					represents variable value
* [[System.Variables|system_variables]] 					represents variables value

### Interface

* [[System.IAttribtue|system_iattribtue]] 					used as the interface of attributes
* [[System.IInitAttribute|system_iinitattribute]] 				use as the interface to modify the target's definition
* [[System.IApplyAttribute|system_iapplyattribute]] 				used as the interface to apply changes on the target
* [[System.IAttachAttribute|system_iattachattribute]] 			used to attach datas to the target
* [[System.ICloneable|system_icloneable]] 					used as the interface of the object clone
* [[System.IEnvironment|system_ienvironment]] 				used as the interface of the code environment
* [[System.IContext|system_icontext]] 					used to share datas within the context, this is designed for multi-os thread platforms
* [[System.Toolset|system_toolset]] 						contains several useful apis

### Class

* [[System.Delegate|system_delegate]] 					normally used as event handlers
* [[System.Exception|system_exception]] 					represents errors that occur during application execution
* [[System.Module|system_module]] 						represents the tree containers for codes, it's the recommended environment for coding with PLoop
* [[System.Context|system_context]] 						represents the context used as share storages for objects of the **[[System.IContext|system_icontext]]**
* [[System.Runtime|system_runtime]] 						represents the runtime informations, like add watch for new generated types


## System/Text.lua - provide the interface for encoding

### Class

* [[System.Text.Encoding|system_text_encoding]]			represents the character encoding

## System/IO.lua - provides the basic support for input and ouput

### Class

* [[System.IO.TextWriter|system_io_textwriter]]			provides the abstract text writer
* [[System.IO.TextReader|system_io_textreader]]			provides the abstract text reader

## PLoop/System/Serialization.lua - provides the types for object serialization & deserialization

### Attribute
* [[System.Serialization.__Serializable__|system_serialization___serializable__]] 	indicates a class or custom struct type is serializable
* [[System.Serialization.__NonSerialized__|system_serialization___nonserialized__]] 	indicates a member in struct or a property in class can't be serialized

### Struct

* [[System.Serialization.Serializable|system_serialization_serializable]]		represents the serializable objects
* [[System.Serialization.SerializableType|system_serialization_serializabletype]]	represents the serializable object types

### Interface

* [[System.Serialization|system_serialization]] 					provide several APIS to serialize object to data or deserialize data to object
* [[System.Serialization.ISerializable|system_serialization_iserializable]]		represents classes that manage the object serialization & deserialization by themselves

### Class

* [[System.Serialization.SerializationInfo|system_serialization_serializationinfo]]	used by ISerializable classes so they can save or get name-value pairs in it.
* [[System.Serialization.FormatProvider|system_serialization_formatprovider]]		provides a format for serialization. Used to serialize the table data to target format or convert the target format data to the table data

## System/Date.lua - provide types for date management.

### Struct
* [[System.TimeFormat|system_timeformat]] 					represents valid time format strings

### Class
* [[System.Date|system_date]]							represent the date object

## System/Logger.lua - provide types for log system:

### Enum
* [[System.Logger.LogLevel|system_logger_loglevel]]				provide log levels

### Class
* [[System.Logger|system_logger]] 						provide the management of loggers

## System/Collections.lua - provide the interface of collections

### Interface

* [[System.Collections.Iterable|system_collections_iterable]] 		it's the interface of collections

## System/Recycle.lua - provide type for object recycling

### Class

* [[System.Recycle|system_recycle]]						used to generate objects and recycle them

## System/Threading.lua - provide support for coroutine programming

### Attribute

* [[System.Threading.__Async__|system_threading___async__]]  		used to wrap a method or function to run it within coroutines fetched from thread pool
* [[System.Threading.__Iterator__|system_threading___iterator__]]  		used to wrap a method or function as iterator which is process within coroutines fetched from thread pool

### Interface

* [[System.Threading.ILockManager|system_threading_ilockmanager]] 	represent an interface for lock manager

### Class

* [[System.Threading.ThreadPool|system_threading_threadpool]]		used to generate recyclable coroutines for thread or iterator
* [[System.Threading.Task|system_threading_task]]			represent a task type used to simplify the work of writing asynchronous code



## System/Collections/List.lua - provide the collections types for list

### Interface

* [[System.Collections.IList|system_collections_ilist]]			represents the list collections that we only care it's elements
* [[System.Collections.ICountable|system_collections_icountable]]		represents the countable list collections
* [[System.Collections.IIndexedList|system_collections_iindexedlist]]		represents the indexed list collections who can use obj[idx] to access elements

### Class

* [[System.Collections.List|system_collections_list]]				it's the basic list collection type
* [[System.Collections.ListStreamWorker|system_collections_liststreamworker]]	it used to provide stream operations for IList objects.

## System/Collections/Dictionary.lua - provide the collections types for dictionary

### Interface

* [[System.Collections.IDictionary|system_collections_idictionary]]		represents the key-value pair collection types

### Class

* [[System.Collections.Dictionary|system_collections_dictionary]]				it's the basic dictionary collection type
* [[System.Collections.DictionaryStreamWorker|system_collections_dictionarystreamworker]]	it used to provide stream operations for IDictionary objects.

## System/Collections/IIndexedListSorter.lua - used to provide several sort method for IIndexedList objects.

## System/Collections/Array.lua - it provide the a template class to generate array of objects.

### Class

* [[System.Collections.Array|system_collections_array]]					you can used it to create object arrays and assign event handlers.



## System/Serialization/LuaFormatProvider.lua - provide format for lua data

### Class

* [[System.Serialization.LuaFormatProvider|system_serialization_luaformatprovider]]	it use the lua table as the serialization format

## System/Serialization/StringFormatProvider.lua - provide format for string data

### Class

* [[System.Serialization.StringFormatProvider|system_serialization_stringformatprovider]]	it use the string as the serialization format



## System/Text/UTF8Encoding.lua - provides the encoding for UTF-8

### Class

* [[System.Text.UTF8Encoding|system_text_utf8encoding]]		represents the UTF-8 encoding

## System/Text/UTF16Encoding.lua - provides the encoding for UTF-16

### Class

* [[System.Text.UTF16EncodingLE|system_text_utf16encodingle]]		represents the utf-16 encoding with little-endian
* [[System.Text.UTF16EncodingBE|system_text_utf16encodingbe]]		represents the utf-16 encoding with big-endian.
