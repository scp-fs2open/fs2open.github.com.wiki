Currently there is no universal coding style but if you change an existing file the existing style should be kept.

# Usage of C++ features
We currently have a minimum target of VS 2015 so the used C++ features should be available in that version. At the moment we have no hard limits on what GCC or clang version needs to be supported though.

This means that all of C++11 and a decent amount of C++14 can be used.

## Specific language features

### RTTI and `dynamic_cast`
RTTI may be used to dynamically query the type of an object at runtime

### nullptr
All new code should use a comparison with `nullptr` instead of `NULL` (or treating the pointer as a boolean); in other words, `if (ptr != nullptr)` is preferred to `if (ptr != NULL)` or `if (ptr)`.