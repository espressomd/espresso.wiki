These are the draft release notes for ESPResSo 4.1.4. The candidate branch is currently in [jngrad/espresso:4.1.4rc](https://github.com/jngrad/espresso/tree/4.1.4rc).

We are pleased to announce the release of ESPResSo 4.1.4. 
This release provides a number of corrections for ESPResSo 4.1.
We recommend that this release be used for all production simulations.
The interface has not been changed between ESPResSo 4.1.3 and 4.1.4.
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on https://github.com/espressomd/espresso


Feature configuration at compile time:

General corrections and improvements:

* Fix a bug in the LB CPU implementation that lead to incorrect LB shear stress tensors in thermalized fluids since 4.1.0 (#3847)

* Fix range checks in the OIF code that failed to raise `TypeError` exceptions (#3846)

Documentation and tutorials corrections and improvements:

* Explain the discrepancy between the Gay-Berne fomula from the user guide and from the orginal paper (#3839)

Build system and platform-related corrections and improvements:

* Fix CMake warnings raised by CMake 3.17 and above (#3830, #3845, #3859)

Improved testing:

Under the hood changes:
