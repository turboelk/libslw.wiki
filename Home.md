Welcome to the libslw wiki!

This is the home of `libslw`, a library dedicated to make easier the lives of programmers working with Lua. Features include working 2-way communication, no heap-allocated resources, and a (for the moment very brittle) state sharing mechanism.

Now, to the warnings: This library isn't intended to let you skip learning the (to the beginner) sometimes un-intuitive API. In fact, it might make it harder for you! If you don't know how the API works, or if you need a reminder, [this is probably the number one resource](http://pgl.yoyo.org/luai/i/_) you should look at (it's even better than the official manual, IMHO)!

Most of this library has been some-what tested in battle, using Lua v 5.1. There are bugs, and you probably shouldn't invest your life in it.

Lastly, here's a few examples:

1. Exchange information back and forth

```C++
#include <iostream>
#include "slw/state.h"
#include "slw/field.h"
#include "slw/types.h"

int main() 
{
    slw::State state;
    slw::Field field(state);

    auto name = field.field<slw::string_t>("name");
    auto age = field.field<slw::number_t>("age");
    auto feet = field.field<int>("age", 2);

    name = "Marcus Skarpsvärd";
    age = 25;

    state.dostring("print(name)");
    state.dostring("print(age)");
    state.dostring("age = 26");

    std::cout << std::to_string(age) << std::cout;
    return 0;
}
```

2. Register native callbacks (and using non-native functions)

```C++
#include <iostream>
#include "slw/state.h"
#include "slw/call.h"

int prints(slw::State &state, void *user)
{
    if (!state.top())
        return 0;

    std::cout << (const char *)user << std::endl;

    slw::Call print(state, "print");
    print.set_param(state.top());
    print.call(0);
    return 0;
}

int main() 
{
    const char *register_time_user_data = "Also, register-time user data!";

    slw::State state;
    slw::Call c_prints(state, "prints", prints, register_time_user_data);
    slw::Call l_prints(state, "prints");

    l_prints.param(slw::string_t("Hello, world. From Lua!"));
    l_prints.call(0);
    return 0;
}
```

Planned pages:

* General usage
    - [The State][0]
    - [Manipulating stack values][1]
    - [Accessing Lua-fields, from C++][2]
    - [Registering fields, functions][3]
    - [Accessing C++-fields, from Lua][4]
    - [Calling Lua-defined functions][5]
    - [Calling C++-registered functions][6]
* [Building][7]
* [Linking][8]
* Development
    - [Goals of this project][9]
    - [Code layout][10]
* [Bugs, support][11]

[0]: https://github.com/Defavlt/libslw/wiki/The-State
[1]: https://github.com/Defavlt/libslw/wiki/Manipulating-stack-values
[2]: https://github.com/Defavlt/libslw/wiki/Accessing-Lua-fields-from-C++
[3]: https://github.com/Defavlt/libslw/wiki/Registering-fields-functions
[4]: https://github.com/Defavlt/libslw/wiki/Accessing-C++-fields-from-Lua
[5]: https://github.com/Defavlt/libslw/wiki/Calling-Lua-defined-functions
[6]: https://github.com/Defavlt/libslw/wiki/Calling-C++-registered-functions
[7]: https://github.com/Defavlt/libslw/wiki/Building
[8]: https://github.com/Defavlt/libslw/wiki/Linking
[9]: https://github.com/Defavlt/libslw/wiki/Goals-of-this-project
[10]: https://github.com/Defavlt/libslw/wiki/Code-layout
[11]: https://github.com/Defavlt/libslw/wiki/Bugs-support