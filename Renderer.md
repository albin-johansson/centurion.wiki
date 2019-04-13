## Description
The `Renderer` class is provides rendering functionality for a `Window` instance. 

## Interface

```c++
explicit Renderer(SDL_Renderer* renderer)
```

| param            | description                                                                                    |
|-----------------:|:-----------------------------------------------------------------------------------------------|
| renderer         | a pointer to the SDL_Renderer that will serve as the internal representation of the `Renderer` |

---

```c++
static std::shared_ptr<centurion::visuals::Renderer> Create(SDL_Renderer* renderer)
```
Creates and returns a smart pointer to a `Renderer` instance.

| param            | description                                                     |
|-----------------:|:----------------------------------------------------------------|
| renderer         | a pointer to the SDL_Renderer used to create the new `Renderer` |

---

## Code

```c++
#include <SDL.h>
#include <centurion_visuals.h>

using namespace centurion::visuals;

void Foo() {
  // ... code creating SDL_Renderer* sdlRenderer
  Renderer renderer = Renderer(sdlRenderer);
  renderer.SetColor(Color::BLUE);
  renderer.RenderOutlinedRect(48, 120, 205, 92);
}

```

---
