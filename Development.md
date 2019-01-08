# Developer Documentation
Please read the [development section in the documentation](http://espressomd.org/html/doc/dg.html).

# Debugging
The `pypresso` script has options to use common debugging tools with
Espresso. Currently supported are `gdb`, `lldb`, `valgrind`, `cuda-gdb`,
`cuda-memcheck`. They can be used like
```
pypresso --<TOOL> <OTHER_ARGS>
```
e.g. do use `gdb` to debug Espresso running `my_script.py`, you can issue
```
pypresso --gdb my_script.py
```
To pass additional arguments, you can do
```
pypresso --TOOL=<ADITIONAL_ARUGMENTS> <OTHER_ARGUMENTS>
```
e.g. to use `gdb` and directly run the program until main, you can use
```
pypresso --gdb="--exec=start" my_script.py
```

# Ccache
When developing on Espresso build times can be
reduced by using [ccache](https://ccache.samba.org/). Starting from cmake 3.4
This can be easily configured as a cmake compiler
launcher by running
```
cmake -DCMAKE_CXX_COMPILER_LAUNCHER=ccache .
```
in the build dir.

# Applying formatting locally

To apply the formatting enforced in the CI on your local tree, you can run
```
maintainer/CI/fix_style.sh
```
from the Espresso source tree. This requires Clang 6.0 and autoepep8 0.9.1.
If your distro has a different version of autopep8, you can use virtualenv as follows to create an environment with the correct version.
```
virtualenv es-ci
. es-ci/bin/activate.sh
pip install autopep8==0.9.1
```
This will create a directory es-ci. You can use a different name.
To activate it for the current shell:
```
. es-ci/bin/activate
```
Tested on Ubuntu 18.04.


