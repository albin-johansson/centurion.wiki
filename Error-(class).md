The `Error` class provides a simple interface for obtaining information about errors raised by the SDL2 libraries.

Header: [error.h](../../blob/master/include/error.h)

### Public API
Returns a description of the last SDL error as a raw literal string.
```C++
[[nodiscard]] 
static const char* descriptionf() noexcept
```
---

Returns a description of the last SDL error as a string.
```C++
[[nodiscard]] 
static std::string description() noexcept
```
---

Returns a string that represents an error message. The returned string has the format "Error: ...", where ... is the description of the error.
```C++
[[nodiscard]] 
static std::string msg() noexcept
```
---

### Examples
```C++ 
#include "error.h"

using namespace centurion;

void foo() {
  // *initialize SDL2 components*

  if (/*something went wrong*/) {
    throw SomeException{"Oh no! " + Error::msg()};
  }
}

```

### Remarks
The Centurion library doesn't raise errors by itself, as the library uses exceptions for error handling. Instead, the SDL error system is treated as a read-only system by the library, used to provide descriptive error messages.
