Define Anonymous features
====

From r142 version, anonymous class|interface|struct|enum can be defined by only give a table|function as the parameter, the feature's name would be set as *Anonymous*.


			Person = class {
				Name = String,
				Age = struct {
					function(value)
						assert(type(value) == "number", "%s must be a number.")
						assert(value > 0, "%s can't be less then zero.")
					end
				},
			}
				

Tips: `class "Name"` would return the definition environment of the _Name_ class, then use the definition environment to control how the whole definition steps. 

When using anonymous table definition, no definition environment will be created, it would reduce the memory cost and prevent environment controlling. It'd be very useful to define some one-time usage features.

For anonymous function definition, the definition environment will be created, but will be directly passed to the function, so environment control on outside would be erased.


		import "System"

		Person = class (function (_ENV)
			property "Name" { Type = String }
			property "Age" { Type = struct {
					function (value)
						assert(type(value) == "number", "%s must be a number.")
						assert(value > 0, "%s must be greater than zero.")
					end
				}
			}
		end)

		-- Error : Age must be a number.
		o = Person{ Name = "Ann" , Age = false }