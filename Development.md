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

# Testing

See the "Running tests" sections for
[unitary tests](https://github.com/espressomd/espresso/wiki/Testing#c-unit-tests),
[integration tests](https://github.com/espressomd/espresso/wiki/Testing#python-integration-tests),
[scripts tests](https://github.com/espressomd/espresso/wiki/Testing#tutorials-samples-benchmarks),
[installation tests](https://github.com/espressomd/espresso/wiki/Testing#installation-tests).

# Benchmarking

The folder [maintainer/benchmarks/](https://github.com/espressomd/espresso/tree/python/maintainer/benchmarks) contains Python scripts for common simulation techniques (P3M algorithm, LJ liquid) and bash scripts to run them for various configurations and commits. In `runner.sh` you can setup custom configuration files and choose the CMake options. In `suite.sh` you need to provide a whitespace-separated list of commits to compare. In `CMakeLists.txt` you may control the simulation setup for each Python script. Run the benchmarks with `bash suite.sh`.

By default, each simulation will run with MPI using 1, 2, 4 and 8 threads. The resulting data will be stored as comma-separated values in file `benchmarks_suite.csv` with the following structure:

```
"commit","config","script","arguments","cores","MPI","mean","ci","steps_per_tick","duration","E1","E2","E3"
"42866e9ef","minimal.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",1,"True",5.187e-04,1.429e-06,5000,51.9,2.99997e+03,1.53013e+03,1.46984e+03
"42866e9ef","minimal.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",2,"True",5.774e-04,1.040e-06,5000,57.7,6.09526e+03,3.02848e+03,3.06678e+03
"42866e9ef","minimal.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",1,"True",1.055e-02,1.098e-05,500,105.5,-4.19896e+02,-2.24895e+03,2.91261e+02
"42866e9ef","minimal.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",2,"True",1.227e-02,4.809e-05,500,122.7,-1.00278e+03,-4.48154e+03,5.34176e+02
"42866e9ef","default.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",1,"True",5.134e-04,8.834e-07,5000,51.3,3.06693e+03,1.54360e+03,1.52333e+03
"42866e9ef","default.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",2,"True",5.815e-04,3.105e-06,5000,58.2,6.05281e+03,3.03229e+03,3.02053e+03
"42866e9ef","default.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",1,"True",1.065e-02,1.910e-05,500,106.5,-5.29829e+02,-2.24792e+03,2.94544e+02
"42866e9ef","default.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",2,"True",1.206e-02,2.081e-05,500,120.6,-9.46529e+02,-4.45675e+03,5.01201e+02
"d810014d2","minimal.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",1,"True",3.367e-04,6.254e-07,5000,33.7,3.04885e+03,1.54099e+03,1.50786e+03
"d810014d2","minimal.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",2,"True",3.665e-04,2.374e-07,5000,36.7,6.01108e+03,3.00683e+03,3.00425e+03
"d810014d2","minimal.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",1,"True",7.998e-03,8.282e-05,500,80.0,-3.89826e+02,-2.20171e+03,2.81005e+02
"d810014d2","minimal.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",2,"True",1.021e-02,1.154e-05,500,102.1,-8.66477e+02,-4.47854e+03,5.60106e+02
"d810014d2","default.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",1,"True",5.370e-04,4.231e-07,5000,53.7,3.06735e+03,1.51151e+03,1.55584e+03
"d810014d2","default.hpp","lj.py","--particles_per_core=1000 --volume_fraction=0.50",2,"True",6.300e-04,7.670e-06,5000,63.0,6.01473e+03,3.08165e+03,2.93309e+03
"d810014d2","default.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",1,"True",8.838e-03,4.925e-05,500,88.4,-4.73447e+02,-2.27323e+03,3.01760e+02
"d810014d2","default.hpp","p3m.py","--particles_per_core=1000 --volume_fraction=0.25 --prefactor=4",2,"True",1.192e-02,3.188e-05,500,119.2,-9.92249e+02,-4.51920e+03,6.06161e+02
```

where `mean` is the average time for 30 integration loops of n=`steps_per_ticks` integration steps, `ci` is the 95% confidence interval of the mean, `duration` is the total run time, `E1`/`E2`/`E3` are energy variables for debug purposes. This data can be processed in a spreadsheet software to determine speed-up and slow-downs of particular commits compared to a reference commit.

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


