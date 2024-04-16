# Welcome!

This is the home of `libslw`, a library dedicated to make easier the lives of (C++-)programmers working with Lua. Features include no heap-allocated resources, and working 2-way communication.

This library isn't intended to let you skip learning the (to the beginner) sometimes un-intuitive API. 
In fact, it might make it harder for you! If you don't know how the API works, or if you need a reminder, [there's an official manual](https://www.lua.org/manual/5.3/).

_Most of this library has been some-what tested in battle, using Lua v 5.1. There are bugs, and you probably shouldn't invest your life in it._

## Examples:

### 1. Exchange information back and forth

```C++
#include <iostream>
#include "lua.hpp"
#include "slw/types.hpp"
#include "slw/state.hpp"
#include "slw/functional.hpp"

int main() 
{
    slw::shared_state state = make_state();

    const char *script =
        "person = {}\n"
        "person.name = 'Bob'\n"
        "person.has = {}\n"
        "person.has.towels = 42\n"
        "person.has.pets = {}"
        "person.is = {}\n"
        "person.is.safe = (person.has.towels == 42)\n";

        slw::reference person { state, "person" };
        slw::reference person_name { state, person, "name" };
        slw::reference person_safe { state, person, "is.safe" };

        auto name = slw::as<slw::string_t>(person_name);
        auto safe = slw::as<slw::bool_t>(person_safe);

        std::cout 
            << std::to_string(name) << ": Safe? " 
            << std::to_string(safe) 
            << std::cout;

        std::cout 
            << std::to_string(slw::as<slw::string_t>(person["name"]) == slw::as<slw_string_t>(person_name))
            << std::cout;

        return 0;
}
```

### 2. Register native callbacks

```C++
#include <iostream>
#include "slw/state.h"
#include "slw/call.h"

slw::string_t print_name(const slw::string_t &name)
{
    std::cout << "print_name(\"" << name << "\")" << std::cout;
    return "Success!";
}

int main() 
{
    // No need to typedef unless you want to. You can use the type directly, as is.
    typedef slw::callable_t<slw::string_t, slw::string_t> print_name_t;
    print_name_t print_name_f { 
        state, 
        print_name 
    };

    slw::run(state, "fns = {}");
    slw::reference fns { state, "fns" };
    // Make the function available to the Lua state
    fns["print_name"] = print_name_f;
    
    slw::run(state, "success = print_name('Bob')");
    slw::reference success { state, "success" };
    // "Success!"
    std::cout << slw::as<slw::string_t>(success) << std::endl;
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