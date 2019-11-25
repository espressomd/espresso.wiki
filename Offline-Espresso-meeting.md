# The meeting

There is an offline Espresso meeting held at the ICP every 3 weeks. There issues that
came up in the development are discussed as well as plans and experiences are exchanged.
Everybody who wants to attend in person or via video conferencing is welcome to do so.
Please contact one of the maintainers for further information.
If you want to discuss an issue feel free to add it to the List in the next section.

## Date

The scheduled date for the next meeting is November 26th.

## Agenda for next meeting
- Minimal required dependency versions for 4.2 ([#3093](https://github.com/espressomd/espresso/issues/3093))
  - CMake
    - We currently officially require 3.4. Doesn't actually work in all environments. 
    - 3.10? (Ubuntu 18.4)
    - FetchContent module is of importance and is available in 3.11
    - Newer versions (currently 3.13) can be installed with `pip install --user cmake`
  - Boost
    - We currently require 1.55
    - 1.65? (Ubuntu 18.04)
    - 1.65 would let us remove most custom handling for compiler/boost version combos
    - Some 32-bit relevant bug fixes came with 1.67
    - Boost.qvm which we might use came with 1.62
    - Boost has to be built manually due to boost-mpi 
  - Cuda
    - Our cluster currently runs 9.1. That's the only reason to still support that
  - Python 3.6
  - Cython
    - We require 0.23 but have had to work around quite a few issues already
    - More current Cython can easily be installed from pip.
- ELC and MMM2d
- Release cycle and release check lit 
  - Aims: 
    - Avoid issues discovered after the release during packaging
      - Testing Fedora buids incl odd architectures on their infrastructure: Copr ([#3312](https://github.com/espressomd/espresso/issues/3312))
    - Shorten preparation time for bugfix releases
      - Limit grammar and spell checks to release notes
      - Is it worth autmating file header and author list checking further
      - If we go for the Fedora build service, this replaces the emulated builds on odd architectures
- submodules

# Proceedings of the Espresso meeting
- [2019-11-05](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-11-05)
- [2019-10-16](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-10-16)
- [2019-08-06](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-08-06)
- [2019-06-25](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-06-25)
- [2019-05-07](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-05-07)
- [2019-04-29](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-04-29)
- [2019-04-16](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-04-16)
- [2019-03-26](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-03-26)
- [2019-03-05](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-03-05)
- [2019-02-12](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-02-12)
- [2019-01-22](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-01-22)
- [2018-09-11](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2018-09-11)
