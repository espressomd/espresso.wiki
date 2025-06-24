# Proceedings of the 2025 ESPResSo meetings
## 2025-06-24

### Shared memory short-range loop

* Verlet list is fully parallel
* force calculation scales reasonably well
* conversion from AoS to SoA currently doesn't scale well, needs to be investigated further

### Lattice-Boltzmann improvements

* zero-centered LB
   * background fluid density is normalized to 1
   * LB population field now stores deviations from the equilibrium population
   * improves numerical accuracy in single-precision kernels
* combined stream-collide kernels
   * single-step streaming and collide
   * 5% speed-up on CPU, 20% speed-up on GPU
   * LB populations now refer to post-collide populations
* MPI+OpenMP LB
   * OpenMP scales better than pure MPI up to 4 threads, beyond that MPI is more favorable
   * some parts of the LB code that are MPI-parallel are OpenMP-serial, needs further work

## 2025-04-29

### Shared-memory parallelism

* MPI: tasks share data by serializing/communicating/deserializing buffers
* SMP: tasks can access each other's data (both read and write)
   * care must be taken to avoid race conditions
   * use abstraction layers (Kokkos, Cabana)
* single-node calculations use OpenMP, multiple-nodes calculation use MPI+OpenMP
* for small parallel jobs, users will most often use OpenMP instead of MPI

## 2025-03-04

### Current progress

* MSD accumulator seems to yields incorrect values after 1 million time steps
* LB GPU implementation doesn't yet support more than 1024 grid point in any direction ([walberla/walberla#255](https://i10git.cs.fau.de/walberla/walberla/-/issues/255))
* EK flux boundary conditions are not stable in the ghost layer
* Heffte re-implementation of the P3M algorithm now works on 1 MPI rank

### NpT-ensemble based on the MTK equations

* current NpT implementation has convergence issues
* current NpT implementation yields incorrect compressibility for a WCA gas
* Nosé–Hoover implementation yields correct compressibility for a WCA gas

### Kokkos-based short-range force calculation

* leverage shared-memory parallelization with Cabana data structures
* store particle cells as a struct of arrays (SoA) instead of the currently implemented array of structs (AoS)
* Cabana leverages Kokkos to run algorithms with various backends, such as OpenMP, CUDA, SYCL, HPX

## 2025-02-11

### Diffoscope

* Diffoscope packager workflow articles on [Fedora Magazine](https://fedoramagazine.org/use-diffoscope-in-packager-workflows/) and [Fedora Project](https://docs.fedoraproject.org/en-US/reproducible-builds/)
   * relevant for open source software that leverages code-generation (Cython, PyStencils)
   * ESPResSo 4.2 now produces reproducible builds on Fedora Rawhide
   * howtos for [Fedora](https://fedoraproject.org/wiki/Changes/ReproduciblePackageBuilds) and [Debian](https://wiki.debian.org/ReproducibleBuilds/Howto)

### Lattice builder

* diamond lattice builder currently being implemented for pyMBE
* offers finer control over network topology, functionalization and coarse-graining workflows