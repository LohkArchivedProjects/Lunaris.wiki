# Handling/Initializer

*This is a simple way to initialize the Allegro library (right now).*<br>
*This way you can call them and if I change the core, the functions still the same.*<br>
***By default they're all initialized before main() automatically**. You can disable this by defining `LSW_NO_PRELOAD`, but there's no reason to do that (really). If you want custom setup, **define `LSW_NO_PRELOAD`** then call all `init_*` stuff just to be sure.*

<hr>

### *Example*
```cpp
#include <LSWv5.h>

using LSW::v5;

int main() {
  assert(init_basic()); // start the basics
  assert(init_audio(6)); // start audio stuff with 6 samples
  assert(init_font()); // start font addon
  assert(init_graphics()); // start graphics
  assert(init_keyboard()); // start keyboard input
  assert(init_mouse()); // start mouse input
  assert(init_joypad()); // start joypad/joystick input
  assert(init_touch()); // start touchscreen input
}
```