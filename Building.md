To build wsolve under Linux, you need the following prerequisites:

* CMake (> 3.15)
* A C++ compiler that supports C++17 (tested with GCC)
* [Boost](https://www.boost.org/) (with program_options and thread as static libraries)
* [Google OR-Tools](https://github.com/google/or-tools)

After making sure all prerequisites are met you can build wsolve:

1. `git clone https://github.com/MaximilianAzendorf/wsolve`
2. `cd wsolve`
3. `mkdir build && cd build`
4. `cmake ..`
5. `make`

Binaries will be written into the `bin`. If you want to execute tests you can run the `wsolve-test` executable.
