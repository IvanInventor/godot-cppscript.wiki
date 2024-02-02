## How to use it
When [configured](https://github.com/IvanInventor/godot-cppscript#installation-as-project-submodule), created target takes care of generating proper class bindings completely, from class registration, to methods/enums/RPC configuration, automatically or via implemented macros.

Start with simple class extending Label node

in `src/example.hpp`
```cpp
// include to extend Label
#include <godot_cpp/classes/label.hpp>

// include to use cppscript macros
#include <cppscript.h>

class Example : public godot::Label {
	GCLASS(Example, godot::Label);
};
```
When rebuilding, `Example` class will be registered and available in editor's node list, no manual registering needed.

![image](https://github.com/IvanInventor/godot-cppscript/assets/43908280/676217af-8f1e-4afb-9e3a-a39a4221650a)

***

Add a method to class and implement it

in `src/example.hpp`
```cpp
class Example : public godot::Label {

public:

	void do_something();

	GCLASS(Example, godot::Label);
};
```
in `src/example.cpp`
```cpp
#include <godot_cpp/variant/utility_functions.hpp>

#include "example.hpp"

using namespace godot;

void Example::do_something() {
	UtilityFunctions::print("GDExtension working!");
}
```
Add node to scene, and attach this script
```postscript
extends Example

func _ready():
	do_something()
```
Rebuild, run scene, and check console

![image](https://github.com/IvanInventor/godot-cppscript/assets/43908280/c4867fe6-38b3-4a93-a878-370503444652)

Again, no manual bindings, method was registered automatically.

***

Add an int property
```cpp
class Example : public godot::Label {

	GPROPERTY(set_intprop, get_intprop);
	int intprop = 100;

public:

	void do_something();

	GCLASS(Example, godot::Label);
};
```
Rebuild, reload project, and check the result

![image](https://github.com/IvanInventor/godot-cppscript/assets/43908280/97861ca4-9d7a-4c3a-82f8-842832454759)

This time, it's not just auto-registered property, it's also auto-generated setter/getter. No time wasted on methods, similar in 90% of use cases.

## What it does automatically
By default, all **public** enums are registered:
- Enums with names register as enums
- Enums without name register as constants
- Enums with [**`GBITFIELD`**](https://github.com/IvanInventor/godot-cppscript/wiki/Macros-reference#gbitfield) macro register as bitfields.

By default, if `auto_methods` on cppscript configuration stage is `True`/`ON`, **`public`** methods are registered automatically. See [**`GMETHOD`**](https://github.com/IvanInventor/godot-cppscript/wiki/Macros-reference#gmethod) macro to force register method.

By default, all registered classes are initialized on `SCENE` stage. See [**`GINIT_LEVEL`**](https://github.com/IvanInventor/godot-cppscript/wiki/Macros-reference#ginit_level_) macro to change init level.

In **`GPROPERTY`** macro, if you specify non-existent setter or getter, it will be generated automatically, and it will even be available in C++ code.

## What it doesn't do automatically
See [**`Macros reference`**](https://github.com/IvanInventor/godot-cppscript/wiki/Macros-reference) for all available macros.

## How does it work?
- Python script parses .hpp headers and generates code to corresponding `.gen/<header_name>.gen.cpp` file
- After that, it also generates 3 files to `src/` directory:
  - **`properties.gen.h`**

    Contains generated setter/getter methods and symbols that get replaced by them in class declaration
  - **`scripts.gen.h`**

    Contains inline functions that ```register_types.cpp``` uses to register classes

  - **`cppscript.h`** - or your custom name

    Small header that you need to include in headers to use cppscript macros.
- Then, your configuration, added to existing SCons/CMake scripts, adds needed paths and sources to targets, and builders compile as usual

## Why unique header name over `cppscript.h` is preferred?
Theoretically, with how i implemented it, it's possible for multiple subprojects of main project to use it, and if some of them need headers of another one, single `cppscript.h` name will cause errors, because it's made to include headers specific to this project. Just renaming your header to unique name will help to avoid future errors.