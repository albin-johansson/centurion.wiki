## Description
The `ApplicationPath` class provides a way to obtain the file path of the application executable.

## Interface
#### `ApplicationPath()`
Basic constructor. Beware that creating an `ApplicationPath` instance may be quite expensive, so avoid to create too many local instances of this class.

***
#### `const std::string GetAbsolutePath() const`
Returns the absolute path of the application executable.

***
#### `const std::string GetRelativePath(const std::string&) const`
Returns a complete file path based on the supplied relative path.

## Code
```c++
#include <centurion_tools.h>
#include <string>

using centurion::tools::ApplicationPath;

void Foo() {
  ApplicationPath appPath;
  std::string relative = appPath.GetRelativePath("resources/bar.png");
  std::string absolute = appPath.GetAbsolutePath();
}

```

## Notes
N/A
