# Writing code

## Source code structure

The source tree has the following structure:

* [src](https://github.com/espressomd/espresso/tree/python/src): the actual source code
   * [utils](https://github.com/espressomd/espresso/tree/python/src/utils): C++ utility functions
   * [core](https://github.com/espressomd/espresso/tree/python/src/core): C++ source code of the simulation core
      * [unit_tests](https://github.com/espressomd/espresso/tree/python/src/core/unit_tests): unit tests
   * [python/espressomd](https://github.com/espressomd/espresso/tree/python/src/python/espressomd): espressomd Python module and its submodules
   * [script_interface](https://github.com/espressomd/espresso/tree/python/src/script_interface): C++ source code which links Python classes to functionality in the simulation core
* [doc](https://github.com/espressomd/espresso/tree/python/doc): documentation
   * [sphinx](https://github.com/espressomd/espresso/tree/python/doc/sphinx): the Sphinx-based documentation (user's guide)
   * [doxygen](https://github.com/espressomd/espresso/tree/python/doc/doxygen): the Doxygen-based documentation (developer's guide)
   * [tutorials](https://github.com/espressomd/espresso/tree/python/doc/tutorials): Jupyter notebooks and pdf files for the introductory tutorials
* [testsuite](https://github.com/espressomd/espresso/tree/python/testsuite): integration tests
* [samples](https://github.com/espressomd/espresso/tree/python/samples): Python samples
* [libs](https://github.com/espressomd/espresso/tree/python/libs): external dependencies
* [maintainer](https://github.com/espressomd/espresso/tree/python/maintainer): files used by the maintainers
   * [configs](https://github.com/espressomd/espresso/tree/python/maintainer/configs): collection of `myconfig.hpp` files which activate different sets of features for testing
   * [benchmarks](https://github.com/espressomd/espresso/tree/python/maintainer/benchmarks): collection of benchmarking Python scripts
   * [CI](https://github.com/espressomd/espresso/tree/python/maintainer/CI): support files for the continuous integration testing run on GitLab-CI and Travis-CI

## Build System

The build system of ESPResSo is based on CMake.

The central source files of the build system are the following:

-  [CMakeLists.txt](https://github.com/espressomd/espresso/tree/python/CMakeLists.txt)
-  Contents of the [cmake](https://github.com/espressomd/espresso/tree/python/cmake) directory
-  The `CMakeLists.txt` files in the `src/`, `doc/`, and `testsuite/` directories and their sub-directories

The most common reasons for editing these files are:

-  adding new source files
-  adding new external dependencies

## Adding New Source Files

To add new files to ESPResSo (like C++ source files or header files) you need to look at the `CMakeLists.txt` in the directory where the file is located. Please note that .hpp header files usually do not have to be added to `CMakeLists.txt`. When contributing significant changes, please add integration tests as detailed in [Testing](https://github.com/espressomd/espresso/wiki/Testing).

# Debugging
The `pypresso` script has options to use common debugging tools with
ESPResSo. Currently supported are `gdb`, `lldb`, `valgrind`, `cuda-gdb`,
`cuda-memcheck`. They can be used like
```
pypresso --<TOOL> <OTHER_ARGS>
```
e.g. do use `gdb` to debug ESPResSo running `my_script.py`, you can issue
```
pypresso --gdb my_script.py
```
To pass additional arguments, you can do
```
pypresso --TOOL=<ADDITIONAL_ARGUMENTS> <OTHER_ARGUMENTS>
```
e.g. to use `gdb` and directly run the program until main, you can use
```
pypresso --gdb="--exec=start" my_script.py
```

# Ccache
When developing on ESPResSo build times can be
reduced by using [ccache](https://ccache.samba.org/). Starting from cmake 3.4,
this can be easily configured as a cmake compiler
launcher by running
```bash
cmake -DCMAKE_CXX_COMPILER_LAUNCHER=ccache .
```
in the build dir.

# Applying formatting locally

To apply the formatting enforced in the CI on your local tree, you can run
```bash
maintainer/CI/fix_style.sh
```
from the ESPResSo source tree. This requires Clang 6.0 and autopep8 0.9.1.
If your distro has a different version of autopep8, you can use virtualenv as follows to create an environment with the correct version.
```bash
virtualenv es-ci
. es-ci/bin/activate.sh
pip install autopep8==0.9.1
```
This will create a directory es-ci. You can use a different name.
To activate it for the current shell:
```bash
. es-ci/bin/activate
```
Tested on Ubuntu 18.04.


