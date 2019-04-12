## Description
The `Screen` class provides information related to the system screen. 

Note! This class utilises the Windows API to obtain the screen dimensions.

## Interface
#### `static int GetWidth()`
Returns the width of the system screen.

***
#### `static int GetHeight()`
Returns the height of the system screen.

## Code
```c++
#include <centurion_tools.h>

using centurion::tools::Screen;

void Foo() {
  int width = Screen::GetWidth();
  int height = Screen::GetHeight();
}

```

## Notes
N/A
