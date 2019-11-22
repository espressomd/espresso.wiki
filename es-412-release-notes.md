These are the draft release notes for ESPResSo 4.1.2.
The candidate branch is currently in [#3337](https://github.com/espressomd/espresso/pull/3337).

We are pleased to announce the release of ESPResSo 4.1.2. 
This release provides a number of corrections for ESPResSo 4.1.
We recommend that this release be used for all production simulations.
The interface has not been changed between ESPResSo 4.1.1 and 4.1.2.
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on https://github.com/espressomd/espresso

General corrections and improvements:

* Fix `espressomd.has_features()` for the corner case where the list of all compiled-in features is passed as argument, returning ``False`` instead of ``True`` (#3318)

Documentation and tutorials corrections and improvements:

* Improved documentation of Monte Carlo methods (#3254, #3330)

Build system and platform-related corrections and improvements:

* List all Python dependencies in `requirements.txt` with the supported version numbers (#3300). Please note that most of them are optional.

* Add `MPIEXEC_PREFLAGS` and `MPIEXEC_POSTFLAGS` to the command lines of parallel tests (#3221)

* Add the `-oversubscribe` flag to the command lines of parallel tests running with OpenMPI v2.X to avoid exiting early from a Python test configured without `MAX_NUM_PROC` on a machine with a hyperthreaded CPU where OpenMPI v2.X is configured such that the number of threads cannot exceed the number of cores (#3335)

* Fix a nvcc compiler warning on the empty config (#3329)

Improved testing:

* Sped-up seven Python tests (#3319)

* Fix a test that broke on s390x architectures with Fedora 31 (#3312)

* Fix a test that broke on i586 architectures with OpenSUSE Tumbleweed (#3327)
