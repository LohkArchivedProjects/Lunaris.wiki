# _Macros/system_work.h

*This header is mainly used to define if the system is X64 or X86 (64 bit or 32 bit).*<br>
*You can use this and check for:*

* **`LSW_X64`**
* **`LSW_X32`**

<hr>

### *Example*
```cpp
#include <LSWv5.h>

#ifdef LSW_X64
const std::string system = "64 bit system";
#else
const std::string system = "32 bit system";
#endif
```