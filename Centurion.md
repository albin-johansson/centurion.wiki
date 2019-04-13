## Description
The `Centurion` class provides the initialization and deinitialization functionality for the Centurion library. 

## Interface

```c++
static void Init()
```
Initializes the library. This method __must__ be invoked before using any of the other components in the Centurion library.

***

```c++
static void Close()
```
Deinitializes the library.

***
```c++
static bool IsInitialized()
```
Indicates whether the library has been initalized. Returns `true` if the library has been initialized, returns `false` otherwise.

## Code
```c++
#include <centurion.h>

using centurion::Centurion;

void Foo() {
  // TODO...
}

int main(int argv, char** argc) {
  Centurion::Init();
  Foo();
  Centurion::Close();
  return 0;
}
```
