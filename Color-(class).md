The `Color` class represents an RGBA color with 8-bit color components. It's designed to reduce the need of multiple different color types in the code, such as `SDL_Color` and `SDL_MessageBoxColor`.

Header: [color.h](../../blob/master/include/color.h)

### API

Creates a color with the hex code #000000FF.
```C++
constexpr Color() noexcept;
```
---

Creates a color. The alpha component is defaulted to 0xFF.
```C++
constexpr Color(uint8_t r, uint8_t g, uint8_t b, uint8_t a = 0xFF) noexcept;
```
---

Creates a color that is a copy of the supplied color.
```C++
Color(const Color& other) noexcept;
```
---

Creates a color by moving the supplied color.
```C++
Color(Color&& other) noexcept;
```
---

Creates a color that is a copy of the supplied SDL color.
```C++
explicit Color(const SDL_Color& color) noexcept;
```
---

Creates a color that by moving the supplied SDL color.
```C++
explicit Color(SDL_Color&& color) noexcept;
```
---

Creates a color that is a copy of the supplied SDL message box color.
```C++
explicit Color(const SDL_MessageBoxColor& color) noexcept;
```
---

Creates a color by moving the supplied SDL message box color.
```C++
explicit Color(SDL_MessageBoxColor&& color) noexcept;
```
---

Copies the components of the supplied color.
```C++
Color& operator=(const Color& other) noexcept;
```
---

Moves the components of the supplied color into the color.
```C++
Color& operator=(Color&& other) noexcept;
```
---

Sets the red component of the color.
```C++
void set_red(uint8_t red) noexcept;
```
---

Sets the green component of the color.
```C++
void set_green(uint8_t green) noexcept;
```
---

Sets the blue component of the color.
```C++
void set_blue(uint8_t blue) noexcept;
```
---

Sets the alpha component of the color.
```C++
void set_alpha(uint8_t alpha) noexcept;
```
---

Returns the red component of the color.
```C++
[[nodiscard]]
uint8_t get_red() const noexcept;
```
---

Returns the green component of the color.
```C++
[[nodiscard]]
uint8_t get_green() const noexcept;
```
---

Returns the blue component of the color.
```C++
[[nodiscard]]
uint8_t get_blue() const noexcept;
```
---

Returns the alpha component of the color.
```C++
[[nodiscard]]
uint8_t get_alpha() const noexcept;
```
---

Returns a textual representation of the color.
```C++
[[nodiscard]]
std::string to_string() const;
```
---

Converts the color to an SDL_Color instance.
```C++
[[nodiscard]]
operator SDL_Color() const noexcept;
```
---

Converts the color to an SDL_MessageBoxColor instance.
```C++
[[nodiscard]]
operator SDL_MessageBoxColor() const noexcept;
```
---

### Examples
```C++ 
#include "centurion.h"

using namespace centurion;

void foo() {
  Window w;
  Renderer r{w};

  r.set_color(Colors::hot_pink);
  r.clear();
  
  /* A bunch of cool rendering... */

  r.present();
}

```

### Remarks
See the `Colors` class for a collection of standard colors.