# Handling/Abort

*Abort is mainly used for exceptions.*<br>
*The main feature is that you can set the function path or identifier, the reason and a level (`abort_level`)*

*The LSW library probably will throw exceptions as Abort.*

<hr>

### *Example*
```cpp
#include <LSWv5.h>

using LSW::v5;

int main() {
  try {
    throw Handling::Abort("Path (from), like __FUNCSIG__", "This is a reason for the exception (details)", Handling::abort::abort_level::GIVEUP);
  }
  catch (const Handling::Abort& err) {
    std::cout << "Error! From " << err.get_from() << ", details: " << err.get_details() << ". ErrCode #" << static_cast<int>(err.get_level()) << std::endl;
  }
}
```