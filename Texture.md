## Description
The `Texture` class is a member of the `centurion::visuals` namespace that represents textures (images). The supported image extensions are `.PNG` and `.JPEG`.

The `Texture` class implements the `Dimensioned` interface.

## Interface

```c++
Texture(SDL_Texture* texture, int width, int height)
```

---

```c++
static std::shared_ptr<centurion::visuals::Texture> Create(SDL_Texture* texture, int width, int height)
```

---

```c++
SDL_Texture& GetSDLVersion()
```

---

```c++
inline int GetWidth() const override
```

---

```c++
inline int GetHeight() const override
```

---

## Code

```c++
#include <SDL.h>
#include <centurion_visuals.h>
#include <memory>
#include <string>

using namespace centurion::visuals;

void Foo() {
  //...
  std::string path = "resources/my_image.png";
  std::shared_ptr<Texture> img = TextureFactory::CreateTexture(path, renderer); // renderer obtained from Window instance
}

```

---
