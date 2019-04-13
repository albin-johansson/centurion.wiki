## Description
The `Window` class represents a top-level frame. 

## Interface
```c++
Window(const std::string& title, int width, int height, uint32_t flags)
```

---

```c++
static std::shared_ptr<centurion::visuals::Window> Create(const std::string& title, int width, int height, uint32_t flags)
```

---

```c++
void Show()
```

---

```c++
void Hide()
```

---

```c++
void Render()
```

---

```c++
void Clear()
```

---

```c++
void Render(centurion::visuals::Texture& texture, int x, int y, int w, int h)
```

---

```c++
void Render(centurion::visuals::Texture& texture, const centurion::geo::Rectangle rect)
```

---

```c++
void Render(centurion::visuals::Texture& texture texture, int x, int y)
```

---

```c++
void RenderFilledRect(int x, int y, int w, int h)
```

---

```c++
void RenderFilledRect(centurion::geo::Rectangle rect)
```

---

```c++
void RenderOutlinedRect(int x, int y, int w, int h)
```

---

```c++
void RenderOutlinedRect(centurion::geo::Rectangle rect)
```

---

```c++
void RenderLine(int x1, int y1, int x2, int y2)
```

---

```c++
void RenderLine(centurion::geo::Point p1, centurion::geo::Point p2)
```

---

```c++
void RenderString(const std::string& str, int x, int y)
```

---

```c++
void SetDrawable(const std::shared_ptr<centurion::visuals::Drawable> drawable)
```

---

```c++
void SetResizable(bool resizable)
```

---

```c++
void SetFont(const std::shared_ptr<centurion:visuals::Font> font)
```

---

```c++
void SetColor(centurion::visuals::Color color)
```

---

```c++
inline int GetWidth() const
```

---

```c++
inline int GetHeight() const
```

---

```c++
std::shared_ptr<centurion::visuals::Texture> CreateTextureFromString(const std::string& str) const
```

---

```c++
std::shared_ptr<centurion::visuals::Texture> CreateTexture(const std::string& path) const
```

## Code
```c++
#include <SDL.h>
#include <centurion_visuals.h>

using namespace centurion::visuals;

void Foo() {
  int width = 800;
  int height = 600;
  int flags = SDL_WINDOW_HIDDEN | SDL_WINDOW_OPENGL;
  Window window = Window("Title", width, height, flags);
  
  window.Show();
  window.SetColor(Color::WHITE);
  window.Clear();
  window.SetColor(Color::RED);
  window.RenderFilledRect(100, 100, 200, 150);
  window.Render();
}

```