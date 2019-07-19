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

The folder [maintainer/benchmarks/](https://github.com/espressomd/espresso/tree/python/maintainer/benchmarks) contains Python scripts for common simulation techniques (P3M algorithm, LJ liquid) and bash scripts to run them for various configurations and commits. In [`runner.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/benchmarks/runner.sh) you can setup custom configuration files and choose the CMake options. In [`suite.sh`](https://github.com/espressomd/espresso/blob/python/maintainer/benchmarks/suite.sh) you need to provide a whitespace-separated list of commits to compare. In [`CMakeLists.txt`](https://github.com/espressomd/espresso/blob/python/maintainer/benchmarks/CMakeLists.txt) you may control the simulation setup for each Python script. Run the benchmarks with `bash suite.sh`.

By default, each simulation will run with MPI using 1, 2, 4 and 8 threads. The resulting data will be stored as comma-separated values in file `benchmarks_suite.csv` with the following structure:

|  commit  |   config    | script |                    arguments                     | cores | MPI  |   mean    |     ci    | nsteps | duration |
|:--------:|:-----------:|:------:|:------------------------------------------------ |:-----:|:----:| ---------:| ---------:| ------:| --------:|
| 42866e9e | minimal.hpp |  lj.py | --particles_per_core=1000 --volume_fraction=0.50 |   2   | True | 5.774e-4 | 1.04e-6 |   5000 |     57.7 |
| 42866e9e | minimal.hpp | p3m.py | --particles_per_core=1000 --prefactor=4          |   2   | True | 1.227e-2 | 4.81e-5 |    500 |    122.7 |
| 42866e9e | default.hpp |  lj.py | --particles_per_core=1000 --volume_fraction=0.50 |   2   | True | 5.815e-4 | 3.11e-6 |   5000 |     58.2 |
| 42866e9e | default.hpp | p3m.py | --particles_per_core=1000 --prefactor=4          |   2   | True | 1.206e-2 | 2.08e-5 |    500 |    120.6 |
| d810014d | minimal.hpp |  lj.py | --particles_per_core=1000 --volume_fraction=0.50 |   2   | True | 3.665e-4 | 2.37e-7 |   5000 |     36.7 |
| d810014d | minimal.hpp | p3m.py | --particles_per_core=1000 --prefactor=4          |   2   | True | 1.021e-2 | 1.15e-5 |    500 |    102.1 |
| d810014d | default.hpp |  lj.py | --particles_per_core=1000 --volume_fraction=0.50 |   2   | True | 6.300e-4 | 7.67e-6 |   5000 |     63.0 |
| d810014d | default.hpp | p3m.py | --particles_per_core=1000 --prefactor=4          |   2   | True | 1.192e-2 | 3.19e-5 |    500 |    119.2 |

where `mean` is the average time for 30 integration loops of `nsteps` integration steps per loop, `ci` is the 95% confidence interval of the mean, `duration` is the total running time. This data can be processed in a spreadsheet software to determine speed-up and slow-downs of commits compared to a reference commit.

When running a benchmark on ICP machines, the machine must be put on drain for the duration of the benchmarks to prevent interference from distributed jobs allocated by the HTCondor scheduling framework. This is best achieved by running the following bash script (for node `takin`):

```bash
node="takin"
condor_drain ${node}
sleep 30 # delay: the drain request takes time
bash suite.sh
condor_drain -c ${node}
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


