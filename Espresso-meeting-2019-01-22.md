# I386 issues and 4.0.1

32-bit specific issue with floating point arithmetic during particle resorting, fixed in [#2454](https://github.com/espressomd/espresso/issues/2454), porting in [#2456](https://github.com/espressomd/espresso/issues/2456)

# Dropping support for older distros in CI

- C++14 is required for new parts of the core
- use up-to-date gcc version
- remove:
    - Ubuntu 14 (LTS ends in April 2019, extended security maintenance after that),
    - CentOS 7 (unless an up-to-date compiler is available)
    - Intel 15 (maybe)
- check which Boost version is installed
- make tutorial for running ES in a Docker container (but needs root), or use FlatPak

# When/how to end Python 2 support

- Python2 won't get new updates after Jan 2020
- Python2 won't be part of standard distributions by default (Ubuntu 20)
- Need to communicate that change to the user base
- Invert CI:
    - use Python3 on all distributions
    - use only one container with Python2 (maxset)
- Start using Jupyter instead of IPython
- Start using Python3 syntax in 4.1 development

# Removal of features without a Python interface

- Features not used and not documented, need to be removed:
    - GHMC (interacts negatively with the core)
    - NEMD
    - MEMD
- Some may be implemented in Scafacos

# Progress on current projects

## LB

- CPU improvements ready for merge, but 30% slow-down on 1 node, need to measure if this slow-down is significant vs. communication slow-down in multi-node simulations
- GPU improvements are in progress

## Local particles

- list of particles, indexed by id:
- previously implemented as an array, needed to be re-updated every time a particle moved from cell to cell
- now implemented as an unordered map, but slower

## Ghost particles

- [#2394](https://github.com/espressomd/espresso/issues/2394)
- simplify reallocation and communication
- improve CPU/GPU work balance

## Tutorial testing

- [#2452](https://github.com/espressomd/espresso/issues/2452)
- add tests for numerical results of tutorials
- create a new CI container testing just the tutorials

## Simplify CMake

- [#2403](https://github.com/espressomd/espresso/issues/2403)

# New Espresso HiWi

- removing code duplicates

# Planning next coding day

- do maintenance on Espresso
- poll to decide on the date
