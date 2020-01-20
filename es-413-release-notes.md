These are the draft release notes for ESPResSo 4.1.3.

We are pleased to announce the release of ESPResSo 4.1.3. 
This release provides a number of corrections for ESPResSo 4.1.
We recommend that this release be used for all production simulations.
The interface has not been changed between ESPResSo 4.1.2 and 4.1.3.
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on https://github.com/espressomd/espresso

General corrections and improvements:

* Add support for the newly released ROCm 3.0 platform (#3386)

* Fix an incorrect feature guard for feature `DIPOLES` (#3403)

* Fix a few non-functional tests (#3419)

* Minor fixes (#3423)

Documentation and tutorials corrections and improvements:

* The active matter tutorial was converted into a Jupyter notebook (#3395).
  LaTeX is no longer needed to build the ESPResSo documentation.

* The Sphinx documentation generation doesn't run in parallel any longer due to plugin `sphinxcontrib.bibtex` throwing a warning when executed with more than one thread in Sphinx v2.3.1 (#3393). The slowdown is not significant (less than a second).

* Clarify the quaternion formalism used in ESPResSo (#3392)

Build system and platform-related corrections and improvements:

* The benchmarks can now be run with any MPI library supported by ESPResSo (#3412)

Improved testing:

* Use specialized assertions in integration tests to generate more helpful error messages (#3419)
