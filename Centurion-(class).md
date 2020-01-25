The `Centurion` class is used to initialize the Centurion library. All that is needed to initialize the library is to create an instance of the class. You don't have to do anything with the instances of this class. It is recommended to create one instance of the class in the beginning of the `main` method. Furthermore, it's safe to create multiple instances of the class. Never use a Centurion component before you've initialized the library.

Header: [centurion.h](../../blob/master/include/centurion.h)

### API
| Member         | Remarks                                         |
|:---------------|:------------------------------------------------|
| `Centurion()`  | Initializes the Centurion library.              |
| `~Centurion()` | Closes the Centurion library.                   |

### Examples

```C++ 

#include "centurion.h"

int main(int, char**) {
  using namespace centurion;
  Centurion c;

  // do stuff...

  return 0;
}

```

### Remarks
Remember that SDL requires the `main` method to have the `main(int, char**)` signature.
