These are the draft release notes for Espresso 4.1.1.
The candidate branch is currently in [#3246](https://github.com/espressomd/espresso/pull/3246).

We are pleased to announce the release of Espresso 4.1.1. 
This release provides a number of corrections for Espresso 4.1.
We recommend that this release be used for all production simulations.
The interface has not been changed between Espresso 4.1 and 4.1.1
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on https://github.com/espressomd/espresso

General corrections and improvements:

* Restore checkpointing mechanism for the steepest descent and NPT integrators, LB and NPT thermostats (#3245)

* Increase the minimum MPI version to 3.0; OpenMPI versions 1.6.5 and lower are no longer supported (#3236)

Documentation and tutorials corrections and improvements:

* Add more detailed installation instructions for ESPResSo and its Python dependencies on MacOS X (#3236)

* Add links to Dockerfiles providing installation instructions for ESPResSo and its Python dependencies on CentOS 7, Fedora 30, Debian 10 and OpenSUSE Leap 15.1 (#3244)

Build system and platform-related corrections and improvements:

* Fix a PYTHONPATH error when ESPResSo is built in a directory containing whitespace characters (#3238)

* Fix several issues when installing ESPResSo via `make install` that lead to import errors in Python (incorrect runtime path, missing shared objects, name collision for submodule `cluster_analysis`) and deprecate the `make install DESTDIR=/path/to/espresso` command in favor of the standard `cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/espresso` command (#3228)

* Fix an issue in mpiio that triggered an assertion in systems with no bonds when ESPResSo is built with stdlibc++ range checking enabled (#3234)

Improved testing:

* Test checkpointing of integrators and thermostats (#3245)

* Testsuite: fix `check_cmake_install` test and add a new CI job to test an installed version of ESPResSo (#3228)
