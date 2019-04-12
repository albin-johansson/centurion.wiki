## Description
The `BooleanConverter` class is used, mainly for readability reasons, to convert `SDL_bool` values to `bool` values and vice versa.

## Interface
#### `static bool Convert(SDL_bool)`
Returns a `bool` that corresponds to the supplied `SDL_bool` value.

***
#### `static SDL_bool Convert(bool)`
Returns an `SDL_bool` that corresponds to the supplied `bool` value.

## Code
```c++
#include <centurion_tools.h>

using centurion::tools::BooleanConverter;

void Foo() {
  bool foo = BooleanConverter::Convert(SDL_bool::SDL_TRUE);
  SDL_bool bar = BooleanConverter::Convert(false);
}

```

## Notes
N/A
