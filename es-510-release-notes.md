These are the draft release notes for ESPResSo 5.1 ([milestone](https://github.com/espressomd/espresso/milestone/15)).

## ESPResSo 5.1

This is a feature release. New functionality is added to ESPResSo.

### Added functionality

* The Lees-Edwards oscillatory shear protocol was extended to support exponential decay (#4966).
* VTK files can write data inside boundary cells via the new parameter `include_boundaries` and write boundary cell information to a new output field `'boundary'` (#5306).
* The pressure tensor and virial calculations now include contributions from dipole-dipole interactions in the dipolar P3M and CPU `DipolarDirectSum` solvers (#5402), dihedral bonds (#5322), and rigid bonds (#5388).
* The dipolar P3M solver now supports the dipole field tracking feature (#5407).
* Monte Carlo methods were entirely rewritten as Python (#4765). Derived classes can now implement their own Monte Carlo acceptance criteria and modify other particle properties.

### Changed requirements

* OpenMP support is now mandatory (#5276). The Kokkos and Cabana libraries have become hard dependencies. The CMake option `ESPRESSO_BUILD_WITH_SHARED_MEMORY_PARALLELISM` introduced in 5.0.0 to enable OpenMP support at the user's discretion was removed.

### Improved documentation

* The electrokinetics tutorial was extended and split into 3 self-contained notebooks (#5405).

### Interface changes

* Monte Carlo methods now take a `system` as argument (#4765).

### Removed functionality

### Performance enhancements

* P3M on the CPU now leverages kokkos-fft for 1 MPI rank, and falls back to heFFTe for 2 and more ranks (#5399). For 1 MPI rank, this brings a speed-up of 12% to 20% depending on the number of threads.
* The short-range Verlet pair loop was completely rewritten and optimized for different combinations of active features, bringing a 7% speed-up for a Lennard-Jones fluid (#5399).
* The particle halo communicator was completely rewritten to implement asynchronous point-to-point communication instead of staggered communication and to overlap ghost force reduction with the second integration step on inner cells (#5404). For 2 and more MPI ranks, this brings a speed-up of 5% to 12% depending on the computer bandwidth for a Lennard-Jones fluid.
* `DipolarDirectSum` now leverages shared-memory parallelization (#5391).
* The bond force calculation now leverages shared-memory parallelization (#5244).
* The pressure and energy calculation kernels now leverage shared-memory parallelization  (#4765).
* Monte Carlo methods now benefit from multithreading (#4765).

### Bug fixes

### Under the hood changes

* Kokkos kernels can now be compiled with CUDA support (#5400)
* Benchmark scripts have be rewritten to allow more fine-grained performance analysis (#5403). The command line argument `--particles_per_core` now considers OpenMP threads as core, i.e. the number of particles per core is multiplied by the number of OpenMP threads times the number of MPI ranks.