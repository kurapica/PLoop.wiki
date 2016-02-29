Lambda Expression
====

*System.Lambda* is a struct that defined to convert lambda expression to a normal function.

A lambda expression is a string like `"a=>a*a"`. The part before the '=>' is the variable definition, the part after '=>' are the function body.

The struct would convert the `"a=>a*a"` to the function

	function (...)
		local a = ...
		return a*a
	end

Normally to say, if the variable definition existed, it would be convert to the first line like `local (variables) = ...`.

The system would try to append a 'return' before the function body, so `a*a` would be converted to the `return a*a`, if it's not a valid lua code, the function body would be used directly, like `a = a + 1;return a`.

The struct would use a weak table to cache those generated functions, so it would't generate the function again unless the previous one has been collected as garbage.

Be aware, the generated function can only access global variables(simply created by loadstring), so if you need to create functions with local variables, just create the lua functions directly.

System.Callable
====

Normally, the lambda expression are used as arguments. When a method need a function as it's parameter(like `List:Sort(compare)` ), it may accept a function, a callable object or a lambda expression, the method only cares how to use them, not the definition of them.

The System.Callable is the type that used to match all the three values(also it'll convert the lambda expression to a real function that the method can use it directly).

Here is an example:


	import "System"

	class "List" (function (_ENV)
		__Arguments__{ Argument(Callable, true, "x,y=>x<y") }
		function Sort(self, compare)
			for i = 1, #self do
				local min = i
				for j = i + 1, #self do
					if compare(self[j], self[min]) then min = j end
				end
				self[i], self[min] = self[min], self[i]
			end
			return self
		end

		__Arguments__{ Argument(Callable, true, print) }
		function Each(self, func)
			for i = 1, #self do
				func(self[i])
			end
		end

		__Arguments__{ Number, Callable }
		function List(self, cnt, generator)
			for i = 1, cnt do
				self[i] = generator()
			end
		end
	end)

	-- Generate 10 random numbers and print them with ascend order
	List(10, "=>math.random(5000)"):Sort():Each()

	-- Generate 10 random numbers and print them with descend order
	List(10, "=>math.random(5000)"):Sort("x,y=>x>y"):Each( print )


The `Argument(Callable, true, "x,y=>x<y")` means an argument of *System.Callable* type, it the value is null, the lambda expression `"x,y=>x<y"` will be used as the default value. 