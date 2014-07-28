enum
====

enum is used to define new value types with enumerated values.

First, an example is used to show how to create a new enum type :

	import "System"

	-- Define a enum data type
	enum "Week" {
		"Sunday",
		Monday = "Monday",
		"Tuesday",
		Wednesday = 3,
		thur = "Thursday",
		"Friday",
		"Saturday",
	}

	-- Access the values like table field, case ignored
	print( Week.SuNday )	-- Sunday
	print( Week.Sunday )	-- Sunday
	print( Week.THUR )	-- Thursday

	print( Week.wedNesday )	-- 3

	-- Call the enum as a function, parse the value to the text
	-- Output : 'WEDNESDAY'
	print( Week( 3 ) )


The true format of the 'enum' function is

	enum( name )( table )

The **name** is a common string word, **enum(name)** should return a function to receive a table as the definition of the enum data type.

In the **table**, for each key-value pairs, if the key is **string**, the key would be used as the value's name, if the key is a number and the value is a string, the value should be used as the value's name, so the 'Sunday' is the value's name in the enum **Week**.

So, you can get the value of an enumeration like a case ignored field, and get the enumeration from the value like a function call, it's a simple value type.


System.__Flags__
---

Sometimes, we may need use the enum values as a combination, like Week.SUNDAY + Week.SATURDAY as the weekend days. We could use the `System.__Flags__` attribute to mark the enum data type as bit flags data type.

Here is the full example :

	import "System"

	System.__Flags__()
	enum "Week" {
		SUNDAY = 1,
		MONDAY = 2,
		TUESDAY = 4,
		WEDNESDAY = 8,
		THURSDAY = 16,
		FRIDAY = 32,
		"SATURDAY",
	}

	-- Output : 64
	print( Week.SATURDAY )

	-- Output : 65
	print( Week.SUNDAY + Week.SATURDAY )

	-- Output : SATURDAY	SUNDAY
	print( Week( 65 ) )


The enumeration values should be 2^n, and the system would provide auto values if no value is set or not correct, so the Week.SATURDAY is 64.

So use the enum type as function to parse the value, will return multi-values of the combination.

---
**[[Namespace|namespace]]** <==============================================> **[[Struct|struct]]**