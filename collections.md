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
	
	* Filter - Filter method is used to filter the element returned by the iterator, if the first argument is callable, the element would be passed to the argument, if return non-false value, the element would be used to do the next job. 

		If the first argument is a string, the filter action would be like :

			if type(element) == "table" then
				local val = element[arg1]
				if type(val) == "function" then val = val(item) end
				if arg2 ~= nil then return val == arg2 end
				return val and true or false
			else
				return false
			end

		The element is the element, and the arg1, arg2 are the Filter's arguments. so, if the arg1 is the method name of the item, it's return value would be used, and if the arg1 is the item's property, the property's value would be used. If the arg2 is existed, the previous value would be used to check the equality with the arg2. So the element would be used for next job if the result is true.

	* Map - The map method is used to convert the element to another value, like the element's property value or method's return value. If the first argument is callable, just pass the element to the callable and the return value would be used for the final job. 

		If the first argument is a string, it also would be checked if it's a method or property, if it is, the property value or method's return value would be used for the final job.


			-- 100, 300, 332
			for _, k in List { {x = 100, y = 200}, {x = 300, y = 400}, {x = 332, y = 450} }:Map("x"):GetIterator() do
				print(k)
			end


			-- 300, 700, 782
			for _, k in List { {x = 100, y = 200}, {x = 300, y = 400}, {x = 332, y = 450} }:Map("i=>i.x+i.y"):GetIterator() do
				print(k)
			end

* Final Method - The final method would traverse the object and finish the stream works.
	* ToList - Convert the result to a *IList* class type, if the argument is not set, the *System.Collections.List* would be used. Example :

			import "System.Collections"

			-- 1,9,25,49,81
			for _, v in List(10):Range(1, -1, 2):Map("x=>x^2"):ToList():GetIterator() do
				print(v)
			end

	* Reduce - combine all the elements into one value, it works like :

			function Reduce(self, func, init)
				for _, obj in self:GetIterator() do
					if init == nil then
						init = obj
					else
						init = func(obj, init)
					end
				end
				return init
			end

			-- Example
			-- 165
			print( List(10):Range(1, -1, 2):Map("x=>x^2"):Reduce("x,y=>x+y") )

	* Each - do a job on each elements, if the first argument is callable, every elements would be passed to the callable and with the reset arguments.

		If the first argument is a string, it would be checked if it's a method, so the method would be called with the rest argument, or if it's a property, the 2nd argument would be assigned to the property.


			import "System"
			import "System.Collections"

			Person = class {
				IncreaseAge = function(self) self.Age = self.Age + 1 end,
				Name = { Type = String, Default = "Noname" },
				Age = { Type = Number },
			}

			lst = List {
				Person { Name = "Ann", Age = 12 },
				Person { Name = "King", Age = 22 },
				Person { Name = "Sam", Age = 24 }
			}

			lst:Each("IncreaseAge")

			-- 13
			print(lst[1].Age)

			lst:Each("Age", 30)

			-- 30
			print(lst[2].Age)



IDictionary & Dictionary
====


The *IDictionary* is the basic interface for dictionary types that contains key-value pairs.

The *Dictionary* is a basic class, defined like :

		class "Dictionary" (function (_ENV)
			extend "IDictionary"

			-----------------------
			-- Property
			-----------------------
			property "Items" { Type = Table, Default = function(self) return {} end }

			-----------------------
			-- Method
			-----------------------
			function GetIterator(self) end

			function Add(self, key, value) end

			function Remove(self, key) end

			-----------------------
			-- Constructor
			-----------------------
			__Arguments__{ }
			function Dictionary(self) end

			__Arguments__{ Table }
			function Dictionary(self, tbl) end

			__Arguments__{ Table, Table }
			function Dictionary(self, lstKey, lstValue) end

			__Arguments__{ IDictionary }
			function Dictionary(self, dict) end

			__Arguments__{ IList, IList }
			function Dictionary(self, lstKey, lstValue) end

			function __call(self)  end
		end)

To avoid the key has conflict with methods, the Dictionary use _Items_ property to save the real key-value pairs table. Also the `__call` is used to call the _GetIterator_ method.

Like the *IList*, the *IDictionary* system also has several method :


		interface "IDictionary" (function (_ENV)
			---------------------------
			-- Queue Method
			---------------------------
			__Arguments__{ Callable }
			function Map(self, func) end

			__Arguments__{ Callable }
			function Filter(self, func) end

			---------------------------
			-- Final Method
			---------------------------
			function Keys(self) end

			function Values(self) end

			__Arguments__{ Callable, Argument(Any, true) }
			function Reduce(self, func, init) end

			__Arguments__{ Callable, Argument(Any, true, nil, nil, true)  }
			function Each(self, func, ...) end
		end)

* Queue Method - The queue method would return a *DictionaryStreamWorker* object, so it can continue to add queue method or use final method to finish the jobs.
	* Filter - It use a callable function or object to check the key-value pairs, if the return value is non-false, the key-value pairs would be used for the next job.
	* Map - It use a callable function or object to process on the key-value pairs, the return value would be used as the new value of the key-value pairs.
* Final Method - The final method would finish the stream work.
	* Keys - Return a ListStreamWorker object of the keys, so you can traverse them or use _ToList_ method to create a list on them for further using.

			-- 3,5,6,8,9
			print( Dictionary( List(10), List(10, "=>math.random(500)") ):Filter("k,v=>v>250"):Keys():Reduce("x,y=>y..','..x") )

	* Values - Return a ListStreamWorker object of the values.
	* Reduce - Combine all the key-values pairs to one result, it works like :

			function Reduce(self, func, init)
				for key, value in self:GetIterator() do init = func(key, value, init) end
				return init
			end
	* Each - Call the callable argument on every key-value pairs with reset arguments.

			-- 2	398
			-- 3	462
			-- 8	425
			-- 9	461
			-- 10	300
			Dictionary( List(10), List(10, "=>math.random(500)") ):Filter("k,v=>v>250"):Each(print)



IIndexedList & Sort
====

If a list is extended from *IIndexedList*, the list's object can use several sort methods and a *Reverse* method.


		interface "IIndexedList" (function (_ENV)

			__Arguments__{ Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function Reverse(self, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function InsertionSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function SelectionSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function CombSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function MergeSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function QuickSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function HeapSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function TimSort(self, compare, start, stop) end

			__Arguments__{ Argument(Callable, true, "x,y=>x<y"), Argument(Integer, true, 1), Argument(Integer, true, -1) }
			function Sort(self, func, start, stop) end
			
		end)

All those methods has a _start_ and _stop_ arguments, it can be negative for position count from the tail of the list. Default _start_ is 1, and default _stop_ is -1, so all the list is selected.

The *Reverse* method is used to reverse the list's elements in the selection. Other are sort methods, so it need a compare method to compare every two elements, the default compare is `x<y`.

As the method's name suggest, the *HeapSort* means use Heap sort on the list, so do the others.

The *Sort* method is the default sort method you should use, in it, if sort the whole list, the *table.sort* would be used, it's not stable but quickly, if don't sort the whole list, the *TimSort* would be used to do the job.

If you want a stable sort, the *TimSort* would be your choice, that based on your list's condition.

For the code

		function test(cnt, sortMethod)
			collectgarbage()

			local st = os.clock()

			for i = 1, cnt do
				local lst = List(10000, "=>math.random(500000)")
				lst[sortMethod](lst)
			end

			print(sortMethod, "Cost", os.clock() - st)
		end

		test(100, "Sort")
		test(100, "TimSort")
		test(100, "QuickSort")

In the lua 5.1 :

		Sort	Cost	2.484348
		TimSort	Cost	9.336124
		QuickSort	Cost	4.996041

In the luaJIT :

		Sort	Cost	1.195
		TimSort	Cost	0.496011
		QuickSort	Cost	0.284257

