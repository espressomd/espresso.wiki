# Minimal required dependency versions for 4.2
- Thread: [#3093](https://github.com/espressomd/espresso/issues/3093)
- CMake ([#3090](https://github.com/espressomd/espresso/issues/3090))
   - We currently officially require 3.4. Doesn't actually work in all environments
   - FetchContent module is of importance and is available in 3.11
   - Newer versions (currently 3.13) can be installed with `pip install --user cmake`
   - Move to 3.10 for now (Ubuntu 18.04)
- Boost
   - We currently require 1.55
   - Move to 1.65 (Ubuntu 18.04)
   - 1.65 would let us remove most custom handling for compiler/boost version combos
   - Some 32-bit relevant bug fixes came with 1.67
   - Boost.qvm which we might use came with 1.62
   - Boost has to be built manually due to boost-mpi 
   - Compile boost manually on Ubuntu 16.04 (for CUDA 9.0 Docker image)
- Cuda
   - Our cluster currently runs 9.1. That's the only reason to still support that
   - 9.1 requires a Ubuntu 16.04 Docker image
- Python version
   - Python 3.6 on CentOS 7, Python 3.7 on Debian10
   - Python 3.5 on Ubuntu 16.04 (for CUDA 9.0 Docker image)
- Cython
   - We require 0.23 but have had to work around quite a few issues already
   - More current Cython can easily be installed from pip
   - Move to 0.26 (Ubuntu 18.04)

# ELC and MMM2D
- ELC
   - tests are currently being written ([#3331](https://github.com/espressomd/espresso/issues/3331))
   - ELC bugfix for the potential difference will go in 4.1.2
   - ELC does not work with non-neutral systems
   - Prepare meeting with Christian, Florian, Alex
- MMM2D
   - MMM2D cannot be used for validation of ELC due to code overlap
   - MMM2D interferes with further refactoring or the cellsystem
   - factor MMM2D out, except for the N-squared cellsystem

# Release cycle and release checklist 
- Aims: 
   - Avoid issues discovered after the release during packaging
      - Testing Fedora builds incl odd architectures on their infrastructure: Copr ([#3312](https://github.com/espressomd/espresso/issues/3312))
      - Run these tests manually only for releases
   - Shorten preparation time for bugfix releases
      - Limit grammar and spell checks to minor releases, and to release notes for bugfix releases
      - If we go for the Fedora build service Copr, remove QEMU emulated builds on odd architectures

# Submodules
- keep submodules mechanism for future external contributed features
- alternatives: subtrees, manual download
