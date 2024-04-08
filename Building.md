# Building libslw
## Prerequisites
- All the standard building blocks for C++ and Lua, e.g. cmake, make, a C++17-compliant compiler, Lua, and Lua headers.
## Steps
1. Clone the project, e.g. `git clone https://github.com/Defavlt/libslw.git`
2. Checkout relevant branch, e.g. `v2.0.0` for up-to-date sources, `test` for tests, or `examples` for, you guessed it, example usage.
3. Create a build directory wherever makes sense for you; `~/Projects/libslw-build` for instance.
4. Run cmake from your build directory and point it to the sources; `you@computer:~/Projects/libslw-build$ cmake ~/Projects/libslw`
5. Run make from your build directory; `you@computer:~/Projects/libslw-build$ make`
6. OPTIONAL: Install the project system-wide as sudo with `make build`