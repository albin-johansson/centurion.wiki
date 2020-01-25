The Centurion library is initialized by creating an instance of the `Centurion` class. The library doesn't need to be explicitly closed, as that's handled in the destructor of the created `Centurion` instance.

### API
[`class Centurion`]()

### Remarks
Due to limitations with the Travis CI virtual machines, the library will not initialize any audio components if `CENTURION_NOAUDIO` is defined.

### Example
```C++
//main.cpp

#include "centurion.h"

int main(int, char**) {
  using namespace centurion;
  Centurion c;
  
  // Centurion is now initialized
  
  return 0;
}

```