Overload
====

Overload means we can define many methods with same name and different arguments, the system works for methods(class, struct and interface), constructors(class) and meta-methods(class).

First Lua didn't support overload, and we can't get argument informations from a function. So, an attribute is bring in to solve the problem - `System.__Arguments__`.

So, example first :

	class "Person"

		import "System"

		property "Name" { Type = String, Default = "Anonymous" }
		property "Age" { Type = Number, Default = 0 }

		__Arguments__{ Number } -- Only set age
		function SetInfo(self, age)
			-- Call the SetInfo directly
			return SetInfo(self, "Anonymous", age)
		end

		__Arguments__{ String }  -- Only set name
		function SetInfo(self, name)
			-- Call SetInfo as object method, works same
			return self:SetInfo(name, 0)
		end

		__Arguments__{ String, Number }  -- Set both name & age
		function SetInfo(self, name, age)
			self.Name = name
			self.Age = age

			return self:Display()
		end

		__Arguments__{  }  -- Receive nothing
		function SetInfo(self)
			return SetInfo(self, "Anonymous", 0)
		end

		-- Default, receive any arguments that can't match the __Arguments__ settings
		function SetInfo(self, ...)
			local name, age

			for i = 1, select('#', ...) do
				local value = select(i, ...)

				if type(value) == "string" then
					name = name or value
				elseif type(value) == "number" and value > 0 then
					age = age or value
				end
			end

			return SetInfo(self, name or "Anonymous", age or 0)
		end

		-- Just used to display informations
		function Display(self)
			print(("[Person]%s (%d)"):format(self.Name, self.Age))
		end
	endclass "Person"

	o = Person()

	-- Output : [Person]Oliva (0)
	o:SetInfo("Oliva")


	-- Output : [Person]Anonymous (23)
	o:SetInfo(23)

	-- Output : [Person]Ann (32)
	o:SetInfo("Ann", 32)


	-- Output : [Person]Anonymous (0)
	o:SetInfo()

	-- Output : [Person]King (14)
	o:SetInfo(true, {}, -23, 14, o, "King")


We can see, the **Person** class has two properties, and **two** methods. The **SetInfo** method has 5 function definition with different __Arguments__ settings. 

So, `__Arguments__{ String, Number }` means the function only receive two arguments, first is string, and the second is a number.  And the `__Arguments__{  }` means the function will receive nothing. The function that without the `__Arguments__` setting is the default function for the overload method, and will be called when there is no argument match function existed.


__Arguments__
----

