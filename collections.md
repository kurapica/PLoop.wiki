System.Collections
====

The *Collections* System is defined in four files (until now):

* PLoop/System/Collections.lua : Define the *Iterable* interface, all collections classes should extend it, it has one required method - _GetIterator_, used to return the iterator for the generic *for*. so the collection object can be used like :

		for _, v in obj:GetIterator() do
			-- ...
		end

* PLoop/System/Collections/List.lua : Define several interfaces to support list collections types like *List*, *Stack*, *Queue*, *LinkedList* and etc. Also *List* is defined to support basic list operations like index `list[1], list[-3]`.

* PLoop/System/Collections/IIndexedListSorter.lua : Provide several sort methods for *IIndexedList* interface, *IIndexedList* is defined in the *List.lua*, used to mark the list type's objects are indexable and countable, the *System.Collections.List* has extended the *IIndexedList* interface.

* PLoop/System.Collections/Dictionary.lua : Define interface and the basic *Dictionary* class to support collection types to store key-value pairs.


Iterable
====

All collections types should extend the *Iterable* interface, and define the _GetIterator_ method, here is an example :

		import "System"
		import "System.Collections"

		class "Stack" (function (_ENV)
			extend "Iterable"

			function Push(self, item)
				table.insert(self, item)
			end

			function Pop(self, item)
				return table.remove(self)
			end

			function GetIterator(self)
				return ipairs(self)
			end
		end)

		-- Init
		local o = Stack()
		for i = 1, 10 do o:Push(i) end

		for _, v in o:GetIterator() do
			print(v)
		end


List
====

The List system is based on three interface :

		interface "IList" { Iterable }

		interface "ICountable" { Count = Number } 

		interface "IIndexedList" { IList, ICountable }

The *IList* is the basic interface for list types, it contains several useful method, we'll see in the list stream worker part. When it's extend by a list type, the system would know, when traverse the list's object, we should only be care about the value.

The *ICountable* provide a _Count_ property for the list type.

The *IIndexedList* is used to provide support for the *indexable and countable* list class types, like sort, reverse methods.

Here is a the definition for the *List* class :

		__SimpleClass__()
		class "List" (function (_ENV)
			extend "IIndexedList"

			-----------------------
			-- Method
			-----------------------
			function GetIterator(self) end

			__Arguments__{ Any }
			function Insert(self, item) end

			__Arguments__{ NaturalNumber, Any }
			function Insert(self, index, item) end

			function Contains(self, item) end

			function Remove(self, item) end

			function RemoveByIndex(self, index) end

			__Arguments__{ }
			function List(self) end

			__Arguments__{ IList }
			function List(self, lst) end

			__Arguments__{ System.Callable, Argument(Any, true), Argument(Any, true) }
			function List(self, iter, obj, idx) end

			__Arguments__{ NaturalNumber, Argument(Any, true) }
			function List(self, count, initValue) end

			__Arguments__{ NaturalNumber, Callable }
			function List(self, count, generator) end

			-----------------------
			-- Meta-method
			-----------------------
			function __call(self) end

			function __index(self, idx) end
		end)

* The class is marked as a simple class, so it would try to use the init-table as the object. It has several constructors, here are some examples :

		-- function List(self) end
		--- Create list based on init-table
		lstA = List{ 1, 2, 3, 4, 5 }			

		-- function List(self, lst) end
		--- Traverse the lstA, copy all the elements from lstA to lstB
		lstB = List( lstA )

		-- function List(self, iter, obj, idx) end
		--- Use the lstA's iterator to copy all elements from lstA to lstB
		lstC = List( lstA:GetIterator() )

		-- function List(self, count, initValue) end
		--- Create a 10-count list, every elemnts is "init"
		lstD = List(10, "init")

		--- Create a 10-count list {1, 2, 3, 4, ..., 10}
		lstE = List(10)

		-- function List(self, count, generator) end
		--- Create a 10-count list, elements are random numbers
		lstF = List(10, "=>math.random(1000)")


* The _GetIterator_ is use _ipairs_, we don't need to define it by ourselves.

* The `__call` is defined to use the object's _GetIterator_ method, so we can traverse the list like :

		for _, v in lstA() do
			print(v)
		end

* The `__index` define how the list object treated negative index, `lstA[-1]` means `lstA[#lstA]`, so for a 10-count list, `lstA[-2]` means `lstA[9]`.


IList & ListStreamWorker
====

The *IList* contains several useful methods for all list objects (not only *IIndexedList*) :

		interface "IList" (function (_ENV)
			---------------------------
			-- Queue Method
			---------------------------
			__Arguments__{ String }
			function Map(self, feature) end

			__Arguments__{ Callable }
			function Map(self, func) end

			__Arguments__{ String, Argument(Any, true) }
			function Filter(self, feature, value) end

			__Arguments__{ Callable }
			function Filter(self, func) end

			__Arguments__{ Argument(Integer, true, 1), Argument(Integer, true, -1), Argument(Integer, true, 1) }
			function Range(self, start, stop, step) end

			---------------------------
			-- Final Method
			---------------------------
			__Arguments__{ Argument(IListClass, true) }
			function ToList(self, cls) end

			__Arguments__{ Callable, Argument(Any, true) }
			function Reduce(self, func, init) end

			__Arguments__{ String, Argument(Any, true, nil, nil, true) }
			function Each(self, feature, ...) end
			end

			__Arguments__{ Callable, Argument(Any, true, nil, nil, true) }
			function Each(self, func, ...) end
		end)

* Queue Method - The queue method would return a *System.Collections.ListStreamWorker* object, the object also contains all the queue method and final method(*ListStreamWorker* also extend the *IList* interface), so you can queue several operations in one line like `obj:Range(1, -1, 2):Map("x=>x^2"):Each(print)`, the queue method won't executed until the final method is called. 
	* Range - Range method is used to control the iterator, the arguments is _start_, _stop_, _step_, all can be negative numbers, just be used like `for i = start, stop, step do`. If the obj is extended from *IIndexedList*, we can use `obj:Range(-1, 1, -1)` to create a reverse iterator, if the obj is not extended from *IIndexedList*, the `obj:Range(-1, 1, -1)` would be converted to `obj:Range(1, -1, 1)` for operation, since we can only do one-way traverse for those non-indexable list objects.
	* Filter - Filter method is used to filter the element returned by the iterator, if the first argument is callable, the element would be passed to the argument, if return non-false value, the value would be used to do the next job. 

	If the first argument is a string, the filter action would be like :

			if type(item) == "table" then
				local val = item[feature]
				if type(val) == "function" then val = val(item) end
				if value ~= nil then return val == value end
				return val and true or false
			else
				return false
			end

	*
	* 

* Final Method -
	*
	*
	*