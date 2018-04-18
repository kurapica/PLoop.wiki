System.Date
====

The *System.Date* is defined in the PLoop/Sytem/Date.lua, it provider an useful date class to easy the date-time manipulate.

First an example :

		import "System"

		v = Date.Now

		-- 03/09/16 20:58:21
		print(v:ToString())

		v.Day = v.Day - 9

		-- 02/29/16 20:58:21
		print(v:ToString())


Create a date
====

Normally, you can get the current time by `Date.Now`, _Now_ is a static property of the *Date* class, it would create an date object represent the current time.

Also you can create a date object by two ways :

* Using a number represent the second count from 1970/01/01 00:00:00. Like(Use UTC to avoid time zone) :

		import "System"

		v = Date(0)

		-- 01/01/70 00:00:00
		print(v:ToUTCString())

* Provide year, month, day, hour(optional, default 12), miniute(optional, default 0), second(optional, default 0) to create the date object(the value is used as the system's time zone) :

		import "System"

		v = Date(2016, 3, 3, 8)

		-- 03/03/16 08:00:00
		print(v:ToString())

		-- 03/03/16 00:00:00
		print(v:ToUTCString())


Property
====

There are several properties can used for the Date object :

* Year - The year of the date
* Month - The month of the year, 1-12
* Day - The day of the month, 1-31
* Hour - The hour of the day, 0-23
* Minute - The minute of the hour, 0-59
* Second - The Second of the minute, 0-59
* Time - The time that represent the date and time of this instance from 1970/01/01 00:00:00
* IsDaylightSavingTime - Indicates whether this instance of DateTime is within the daylight saving time range for the current time zone.
* DayOfWeek - The day of the week, sunday is 1, readonly
* DayOfYear - The day of the year, readonly

And the *System.Date*'s static property :

* Now - Get date object of the current time.

Modify the property like Year, Hour and etc, would cause the Date object's value be updated.


Method
====

There are several method that would return a new date object :

* Clone - return a clone object of the date object
* AddYears - Adds the specified number of years to the value of this instance, and return a new date object.
* AddMonths - Adds the specified number of months to the value of this instance, and return a new date object.
* AddDays - Adds the specified number of months to the value of this instance, and return a new date object.
* AddHours - Adds the specified number of hours to the value of this instance, and return a new date object.
* AddMinutes - Adds the specified number of minutes to the value of this instance, and return a new date object.
* AddSeconds - Adds the specified number of seconds to the value of this instance, and return a new date object.


There are two tostring method of the date object :

* ToString([fmt]) - Return a format string that represent the date object.
* ToUTCString([fmt]) - Return a utc format string that represent the data object.

The default fmt is "%c", the job is just done by lua's os.date api. so you can use the format for os.date directly, here is a list :

* %a abbreviated weekday name (e.g., Wed)
* %A full weekday name (e.g., Wednesday)
* %b abbreviated month name (e.g., Sep)
* %B full month name (e.g., September)
* %c date and time (e.g., 09/16/98 23:48:10), default format
* %d day of the month (16) [01-31]
* %H hour, using a 24-hour clock (23) [00-23]
* %I hour, using a 12-hour clock (11) [01-12]
* %M minute (48) [00-59]
* %m month (09) [01-12]
* %p either "am" or "pm" (pm)
* %S second (10) [00-61]
* %w weekday (3) [0-6 = Sunday-Saturday]
* %x date (e.g., 09/16/98)
* %X time (e.g., 23:48:10)
* %Y full year (1998)
* %y two-digit year (98) [00-99]