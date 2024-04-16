# Accessing Lua fields from C++
_Nothing in this guide is meant to be a guide on how to use the Lua C API. If you need a reminder, the [official manual](https://www.lua.org/manual/5.3/manual.html) is an excellent starting point._

## Relevant symbols
* `slw::reference` found in [reference.hpp](https://github.com/Defavlt/libslw/blob/v2.0.0/include/slw/reference.hpp)
* `slw::as`/`slw::is` found in [utility.hpp](https://github.com/Defavlt/libslw/blob/v2.0.0/include/slw/utility.hpp)

## Usage
### Pulling data _from the state_
* Use `slw::is` for type validation, e.g.
```C++
    bool is_string = slw::is<slw::bool_t>(state, bool_ref);
```

* Use `slw::as` for type semi-validated conversion*, e.g.
```C++
    slw::string_t str = slw::as<slw::string_t>(state, string_ref);
```

### Pushing data _to the state_
* Use `operator[]` for data assignment _to a reference_, e.g.
```C++
    slw::reference ref { state, "person" };
    ref["name"] = "Bob";
```

* Use `slw::reference::assign`/`slw::assign` for data assignment _to anywhere in the state_, e.g.
```C++
    state.assign("person.name", "Bob");
    slw::assign(state, "person.name", "Bob");
```


***
* _All numbers have a certain unvertainty to them, as Lua internally represents all numbers as doubles ([actually it's more complex than that](https://www.lua.org/manual/5.3/manual.html#3.4.3), but for convenience sake...); converting "0", for instance, to an unsigned integer - how would you know if it's valid unless you (the compiler, at compile-time) know the_ intension _of who wrote the scripts? The conversion is for your convenience only - if it quacks like a duck, and walks like a duck, it might as well be one._