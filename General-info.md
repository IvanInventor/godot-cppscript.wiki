# How does it work?
- Python script parses .hpp headers and generates code to corresponding `.gen/<header_name>.gen.cpp` file
- After that, it also generates 3 files to `src/` directory:
  - **`properties.gen.h`**

    Contains generated setter/getter methods and symbols that get replaced by them in class declaration
  - **`scripts.gen.h`**

    Contains inline functions that ```register_types.cpp``` uses to register classes

  - **`cppscript.h`** - or your custom name

    Small header that you need to include in headers to use cppscript macros.
- Then, your configuration, added to existing SCons/CMake scripts, adds needed paths and sources to targets, and builders compile as usual