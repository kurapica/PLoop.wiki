System.Module
====

If you open some file in the System folder like _System.Serialization_, you can see there are always one line in each files like :

	_ENV = Module "System.Serialization" "0.1.0"

The *Module* is not a keyword, it's just a class that defined in PLoop's core part. `Module "name"` would return a module object, and call the object with a version string would change the current environment to the module, so any assignment and variable reading would happened in the module.(Don't forget the `_ENV=`, it would make sure the lua 5.2 has no problem with your file).

Advantage
====

In the module:

* You can define any global variables without change or take the changing from the `_G`.
* You can using any root namespace without *import* them(well, not very useful).
* Using *import* won't store all features defined in that namespace into the environment, if you using *import* in the global environment, to make sure you can access all features, the system would try to save all into the global environment, it won't happen in the module, the system would only save what you really want into the module environment.
* Modules are nested, child-module can access any global variables defined in it's parent-module, in the example, `Module "System"` is the parent-module, and the `Module "System.Serialization" is the child-module. The root module can access anything in the `_G`.


Version Control
====

The version string would be like "ver 1.0.1.1.0.1", only numbers at tail would be used as the version number. If a new file with the same module is loaded, the version would be checked, if the version is a greater one(1.1.0 > 1.0.222.222), the file would be loaded, if not error would be raised to stop loading. Normally, it's just a mark.

Example
===

Here is an example for the WOW :[Scorpio](https://github.com/kurapica/Scorpio), the *Scorpio* is inherited the *Module*, you can see what it can be done within special conditions.