# Proceedings of the 2023 ESPResSo meetings

## 2023-03-21

### 4.2.1 bugfix release
- [release notes](https://github.com/espressomd/espresso/wiki/es-421-release-notes) and [PR](https://github.com/espressomd/espresso/pull/4611)
- tasks:
   - checkpointing (Mariano, Ingo, David)
   - Brownian and Langevin dynamics (Christoph, Chinmay)
   - reaction method bugfixes (Pablo, Keerthi, David)
   - active matter tutorial (Somesh)
   - visualizer: arrow materials, collision detection (Ingo)
   - LB GPU (Alex)
- investigate Lees-Edwards effects on cluster analysis, fractal dimension, polymer observables (JN)

### waLBerla GPU progress report
- branch: [jngrad/espresso@walberla_cuda](https://github.com/jngrad/espresso/tree/walberla_cuda)
- `LBWalberlaImpl` class rewritten to instantiate CUDA fields instead of CPU fields
- all LB setters and getters pass the tests, macroscopic accessors are 100% CUDA code
- particle coupling and LB boundaries are implemented
- VTK writers not yet implemented
- needs performance improvements

## 2023-02-06

### waLBerla integration progress report
- checkpointing now works in parallel
- thermalized electrokinetics is not ready yet
- GPU LB is not ready yet (custom interface needs to be written)

### Monte Carlo Python re-implementation
- MC methods were rewritten as Python code by Pablo
- overhead from MPI callbacks in the hot loop (make_reaction_attempt)
- priority is to be able to write the acceptance probability in Python

## 2023-01-17

### Build system changes

* the custom GPU detection code was replaced with native CUDA support from CMake 3.22 ([#4642](https://github.com/espressomd/espresso/pull/4642))
* specify the CUDA compiler and toolkit with `CUDACXX=/path/to/nvcc cmake .. -D CUDAToolkit_ROOT=/path/to/toolkit`

### Upcoming 4.2.1 bugfix release

* bugs with high severity:
   * broken checkpointing: LB boundaries, particle director and dipole moment
   * broken reactions when using concurrent reactions that delete particles
   * broken configurational moves in reactions
   * broken Brownian integration of fixed particles
* draft release notes: [4.2.1](https://github.com/espressomd/espresso/wiki/es-421-release-notes)

### Multiscale proposal

* contributions to community codes: LAMMPS, ESPResSo, waLBerla, kinetic lattice models
* deliverables:
   * filesystem-based environments containing dependencies tailored for HPC (EESSI)
   * waLBerla-ESPResSo integration including CUDA kernels
   * refactoring electrostatics algorithms (e.g. replacing MPI FFT by shared memory FFT)

### waLBerla integration
* ESPResSo is still missing the CUDA setters and getters (populations, density, etc.)
* ekin checkpointing is a work in progress

### Coding day
- planned for mid-February