# The State
_Nothing in this guide is meant to be a guide on how to use the Lua C API. If you need a reminder, the [official manual](https://www.lua.org/manual/5.3/manual.html) is an excellent starting point._

## Relevant symbols
- `slw::shared_state` found in [state.hpp](https://github.com/Defavlt/libslw/blob/0025851af2459972241b90bef2ad59dd661f7a44/include/slw/state.hpp#L35)
- `slw::make_state` found in [state.hpp](https://github.com/Defavlt/libslw/blob/0025851af2459972241b90bef2ad59dd661f7a44/include/slw/state.hpp#L40)
- `slw::open_libs` found in [state.hpp](https://github.com/Defavlt/libslw/blob/0025851af2459972241b90bef2ad59dd661f7a44/include/slw/state.hpp#L45)

## Usage
### Open a new state
    #include "slw/state.hpp"
    int main(int, char)
    {
        slw::shared_state state = slw::make_state();
    }

`state` is now a transparent [std::shared_ptr](https://en.cppreference.com/w/cpp/memory/shared_ptr) to a standard Lua C api [lua_State](https://www.lua.org/manual/5.3/manual.html#lua_State). If you ever need access to the raw pointer as returned by the Lua C API, simply call `state.get()`.

***
- _No need to call `lua_newstate` or `lua_close` as it's all handled behind the scenes. See [state.cpp](https://github.com/Defavlt/libslw/blob/v2.0.0/src/state.cpp) for details._

### Lua standard libraries
The Lua standard libraries is available as well, simply open it by running `slw::open_libs()`. Alternatively, [follow the Lua manual](https://www.lua.org/manual/5.3/manual.html#6) to open individual libraries as you see fit.