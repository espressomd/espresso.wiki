# Steps to end Python2 support

* convert remaining Python2 containers to Python3 -> JN for Linux, Michael for MacOS
* update install files
* setting minimum version in CMake
* check requirements
* communication to users
* updates:
   + autopep from Ubuntu 18
   + jupyter available in Ubuntu 18?

# Documentation of the CI system

* GitLab, Runners, connection between GitHub and GitLab

# Brief info
## Compiling Espresso on bee

* CUDA update on bee
* will take a few days to install espresso again

## Progress on CI reliability

* some technical issues now resolved (timing of OS upgrade and nightly build, configuration issues in CI with GPU-tagged jobs, etc.)
* timeouts still happen
* BW cloud works out-of-the-box

## Documentation checks in CI

* assertion for Doxygen version in Doxygen warnings parser

## CUDA warnings

* enabled in 9.5, treat them as errors

## Espresso summer school

* 2019: reach larger audience
* 2020: consider extending the program with all-atom simulation, WaLBerla? CECAM deadline: July 16th 2019 -> JN + Rudolf
