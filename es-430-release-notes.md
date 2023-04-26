These are the draft release notes for ESPResSo 4.3.0 ([milestone](https://github.com/espressomd/espresso/milestone/12)).


ESPResSo 4.3
============

This is a feature release, i.e., new functionality is added to ESPResSo.

An additional focus of this release is replacing the original
lattice-Boltzmann code by the waLBerla library. This structural
change will allow the community to develop new LB methods via
pystencils and lbmpy and couple them to ESPResSo's molecular
dynamics engine with relative ease.

Added functionality
-------------------

* The `DipolarDirectSumCpu` magnetostatic method now supports replicas and works in a MPI-parallel simulation (#4559).

* LB and EK methods now support setting boundary slip velocities on individual nodes (#4252).

* The OpenGL visualizer now uses different colors for arrows representing fluid velocities and slip velocities (#4252).

* A `ParticleDirectors` observable was added (#4627).

* It is now possible to extract particle neighbor lists with `system.analysis.particle_neighbor_pids()` (#4662). This feature will help prototyping simulations that interface with machine-learned potentials, which take a list of particle positions as input and output the force on the central particle.

Changed requirements
--------------------

* The project now requires a C++17-capable compiler (#4612).

* The Intel oneAPI C++ Compiler is now recognized by the CMake build system (#4532).

* The minimal version of all dependencies was increased (#4532, #4612): CMake >= 3.18, Python >= 3.9, Cython >= 0.29.21, Boost >= 1.74, CUDA >= 11.0, OpenMPI >= 4.0, MPICH >= 3.4.1, GCC >= 8.0, Clang >= 9.0.0, AppleClang >= 11.0.0, Intel C++ Compiler Classic >= 18.0, Intel oneAPI C++ Compiler >= 2021.0, and Python packages versions are pinned on versions available in the Ubuntu 22.04 repository.

* All project-specific CMake options have been renamed (#4612). This change was required to avoid name collisions with external projects. Please refer to the user guide chapter on installing ESPResSo to find out the new option names. Using the old option names will generate warnings, but CMake will carry on and use default values instead of the values you provided. Please don't ignore these warnings when adapting your build scripts.

* The waLBerla package is now a dependency of ESPResSo for all LB and EK methods (#2701).

Feature configuration at compile time
-------------------------------------

* A Gitpod config file is now available to build the code automatically in a remote Gitpod workspace (#4531).

* waLBerla support is opt-in and can be requested with the `-DWITH_WALBERLA=ON` CMake flag (#2701).

* The CMake option `ESPRESSO_CUDA_COMPILER` was removed in favor of the environment variable `CUDACXX` (#4642).

Improved documentation
----------------------

* A Widom insertion tutorial was added (#4546)

* A lattice-Boltzmann sedimentation tutorial was added (#4570)

* The CUDA 11 circular dependency in Ubuntu 22.04 packages is documented (#4642).

Interface changes
-----------------

* The original LB classes `LBFluid` and `LBFluidGPU` were removed in favor of `LBFluidWalberla` and `LBFluidWalberlaGPU` (#2701). Their arguments have also changed, e.g. `dens` became `density` and `visc` became `viscosity`. The `pressure_tensor_neq` property was removed.

* The original EK class `Electrokinetics` was removed in favor of `EKRoutines` (#2701).

* Class attributes expecting 3 boolean values no longer accept integer values (#4541). It is no longer possible to set properties `system.periodicity`, `particle.fix` and `particle.rotation` with e.g. `[1, 1, 1]` or `[0, 0, 1]`.

* ReactionAlgorithm.reaction() now takes `steps` instead of `reaction_steps` as argument for consistency with the MD integrator (#4666)

Removed functionality
---------------------

* The `LBBoundaries` framework was removed (#4381). Shapes can now be passed directly to LB and EK objects.

* The MDAnalysis bindings were removed (#4535)

* The `DipolarDirectSumWithReplicaCpu` method was removed, since the `DipolarDirectSumCpu` method now supports replicas (#4559).

Improved testing
----------------

Performance enhancements
------------------------

Bug fixes
---------

* Inertialess tracers are now integrated along the z-axis (#4714). The regression was introduced in February 2022 and affected the 4.2 branch of ESPResSo.

* Inertialess tracers now throw an exception when attempting to use LB GPU with 2 or more MPI ranks (#4714). Before, tracers on non-root MPI ranks would be silently ignored by the CUDA kernels, and would have a constant velocity, either 0 if the particle never visited the fluid domain on the root rank, or the last known velocity if the particle was once on the root rank. This bug affected all ESPResSo versions.

* Updating an active non-bonded interactions with `interaction.set_params()` now uses the default arguments when optional arguments are missing and raises an error when required arguments are missing (#4558). In previous ESPResSo versions, missing optional and required arguments would be recycled from the previous state of the non-bonded interaction.

* it is no longer possible to change the reaction constant of an existing reaction with a `gamma` value less or equal to 0 (#4666)

* when setting up a reaction method with two or more reactions, a runtime error is raised if a reaction accidentally overwrites the default charge of a specific type with a different value (#4666)

Under the hood changes
----------------------

* Several Clang 16 and GCC 13 compiler diagnostics have been addressed (#4715).

* Most Cython files have been converted to Python files (#4541, #4713).

* Reaction methods are now fully MPI-parallel and now only invalidate the system state after a batch of particle changes have been applied (#4666).

* Project-specific compiler diagnostics are no longer propagated to external projects like waLBerla (#4642).

* The build system now relies on CMake's native CUDA support (#4642).