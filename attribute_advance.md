Custom Attribute Advance
====

More about the `__AttributeUsage__`, first let's see what properties defined in it (System.Reflector.GetProperties can be used to retrieve properties defined in class & interface) :

	for _, prop in ipairs( System.Reflector.GetProperties(__AttributeUsage__) ) do
		print(prop, System.Reflector.GetPropertyType(__AttributeUsage__, prop))
	end

The result is :

	AllowMultiple	System.Boolean
	AttributeTarget	System.AttributeTargets
	Inherited	System.Boolean
	RunOnce	System.Boolean

