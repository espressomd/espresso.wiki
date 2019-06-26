# Feature reports

## State of Lees Edwards integration
- add feature to 4.1 release
- no LB support for now, maybe consider adding it after waLBerla integration

## State of waLBerla integration
- add feature to 4.1 release
- issue with ghost communication of the velocity field for more than 1 node
- issue with EK boundaries

## State of NPT
- volume changes causes interactions with other features
- write tests for more complex systems
- check anisotropic boxes with fixed dimensions
- check terminology in the docs
- discuss in [#2939](https://github.com/espressomd/espresso/pull/2939)

# Date of feature-freeze of 4.1
- [#2894](https://github.com/espressomd/espresso/pull/2894),
  update [Milestone 4.1](https://github.com/espressomd/espresso/milestone/4)
  and [Project 4.1](https://github.com/espressomd/espresso/projects/4)
- release candidate or beta release 1 month before summer school (Oct 7-11 2019)

# Removing AMD GPU support
- fix in [#2937](https://github.com/espressomd/espresso/pull/2937)
- memory management on the GPU is the main issue
- HIP status:
   * three compilers: hcc, HIP and a new Clang feature
   * HIP support made ES more CUDA-compliant during HIP integration
   * HIP support of CUDA code lags behind CUDA releases
   * HIP adds a new layer of complexity
- track logfiles of failed HIP jobs in a dedicated issue
- postpone removal for 2 ES meetings

# Simplifying the CI infrastructure
- kaniko
   * docker-in-docker is not secure, anyone opening a PR can run malicious code as root
   * kaniko is simpler than docker-in-docker, secure, runs everywhere, but caching is broken
- staging branch for docker CI? already done by the deploy stage
- intel compiler
   * requires a license server
   * espressomd/espresso: only activate it on release branches
- QEMU
   * created for the Fedora packages
   * adds a layer of complexity, triggers too many random failures
   * for the slow emulated containers:
      + espressomd/espresso: only activate them on release branches
      + espressomd/docker: build becomes manual
  @RudolfWeeber: I understood the outcome of the discussion as follows: Both, Intel and emulated containers are only built manually and the CI jobs in Espressomd are triggerd manually, before the release is made.

