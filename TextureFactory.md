## Description 
The `TextureFactory` class provides factory methods for creating (heap-allocated) instances of the `Texture` class. It's used internally by other components such as the `Window` class in order to avoid circular dependencies. Beware, this class is not meant to be used directly. Refer to the `Texture` class itself to create heap-allocated instances of `Texture`.
 
## Interface

```c++
static std::shared_ptr<centurion::visuals::Texture> CreateTexture(const std::string& path, SDL_Renderer* renderer)
```
Creates and returns a `Texture` instance, based on the image file located at the supplied path.

| param            | description                                                  |
|-----------------:|:-------------------------------------------------------------|
| path             | the path of the image file                                   |
| renderer         | a pointer to the `SDL_Renderer` used to create the `Texture` |


---

```c++
static std::shared_ptr<centurion::visuals::Texture> CreateTexture(const std::string& path,  
                                                                  const centurion::visuals::Renderer& renderer)
```
__DEPRECATED__ 

~~Creates and returns a `Texture` instance, based on the image file located at the supplied path.~~

| param            | description                                              |
|-----------------:|:---------------------------------------------------------|
| ~~path~~         | ~~the path of the image file~~                           |
| ~~renderer~~     | ~~the `Renderer` instance used to create the `Texture`~~ |


---

## Code

```c++
#include <SDL.h>
#include <centurion_visuals.h>
#include <memory>
#include <string>

using namespace centurion::visuals;

void Foo() {
  // ... code using an SDL_Renderer ...  
  
  std::string path = "foo_image.png";
  std::shared_ptr<Texture> texture = TextureFactory::CreateTexture(path, renderer);  
}

```

---
