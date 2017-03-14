System.Threading
====

The *Threading* is an final interface(can't be extended), it's used to provide features like thread pool and useful attributes to simple the thread usage.


Thread Pool
====

The thread(coroutine)'s creation is expensive compares to the function call, it'll keep some authors away for performance. The *Threading* provide a thread pool, so you can run any function as thread, and the thread will be send back to the pool when your function is finished, so those threads would be re-used again in the next call.

Here is the API used to run functions under thread come from thread pool :

* System.Threading.ThreadCall(func[, ...]) - call the func with arguments and return it's value

        require "PLoop"

        Module "ThreadingTest" "1.0.0" -- Use module so ThreadCall can be used directly

        import "System.Threading"

        -- thread: 00F54CA0
        print(ThreadCall(function()
            return coroutine.running()
        end))

* System.Thrading.Iterator(func[, ...]) - call the func with arguments as an iterator :

        require "PLoop"

        Module "ThreadingTest" "1.0.0"

        import "System.Threading"

        function iter(start, endp)
            for i = start, endp do
                coroutine.yield(i, "i_"..i)  -- yield result for multi-times
            end
        end

        -- Oupput
        -- 1       i_1
        -- 2       i_2
        -- 3       i_3
        for k, v in Threading.Iterator(iter), 1, 3 do print(k, v) end

        -- Also can be used as
        for k, v in Threading.Iterator(iter, 1, 3) do print(k, v) end


Thread Attributes
====

Like the **ThreadCall** and **Iterator**, there are two attribute used to wrap class or object methods:

* __Thread__ [AttributeTargets.Event + AttributeTargets.Method + AttributeTargets.ObjectMethod]
    Used for class|interface's event, class|interface|struct's method, object's method(if its class is marked with `__ObjMethodAttr__`), wrap those functions as thread call.

* __Iterator__ [AttributeTarget = AttributeTargets.Event + AttributeTargets.Method + AttributeTargets.ObjectMethod]
    Used for class|interface's event, class|interface|struct's method, object's method(if its class is marked with `__ObjMethodAttr__`), wrap those functions as iterator call.

        require "PLoop"

        Module "ThreadingTest" "1.0.0"

        import "System"
        import "System.Threading"

        class "Fib" (function(_ENV)
            __Iterator__() __Static__()
            function Get(i, j, max)
                local prev, nxt = i, j

                for i = 1, max do
                    local s = prev + nxt
                    prev, nxt = nxt, s

                    coroutine.yield(i, s)
                end
            end
        end)

        for i, f in Fib.Get(1, 1, 10) do
            print(i, f)
        end


Module & Threading
====

Those attributes support object methods, since the *System.Module* class is marked with `__ObjMethodAttr__`, so we can use `__Thread__` and `__Iterator__` in the module for global functions :

        require "PLoop"

        Module "ThreadingTest" "1.0.0"

        import "System.Threading"

        __Iterator__()
        function Fib(i, j, max)
            local prev, nxt = i, j

            for i = 1, max do
                local s = prev + nxt
                prev, nxt = nxt, s

                coroutine.yield(i, s)
            end
        end

        for i, f in Fib(1, 1, 10) do
            print(i, f)
        end

Define global function in the module's environment is just assign method to the module object, so it'll consume those object method attributes.