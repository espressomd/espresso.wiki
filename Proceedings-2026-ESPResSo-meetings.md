# Proceedings of the 2026 ESPResSo meetings

## 2026-11-24

### Update to pystencils 2

* new code generation based on sweepgen (#5468)
* kernel development will be more sustainable
* kernels for ARM/RISC-V/ROCm could potentially be generated on-the-fly in a reproducible way during the build process with all optimizations of the host hardware enabled, i.e. we would no longer have to ship the kernels with ESPResSo
* merging will be delayed to ESPResSo 5.2 due to the size of the project

## 2026-10-27

### CPU performance benchmarks

* LJ and P3M received major performance updates: non-blocking communication, optimized FFT layouts and plans
* simulations can now run with 1 MPI per node (all cores of a node share work with OpenMP)
   * although, for many MD methods performance improves when allocating more than 1 MPI rank per node
   * the exact distribution of MPI ranks vs OpenMP threads per node to use for best performance depends on the algorithms active in the simulation (e.g. FFT)
   * when using multiple MPI ranks per node, they almost always communicate via shared memory anyway (requires hardware with unified memory)

## 2026-08-18

### 5.1 release update

* [milestone](https://github.com/espressomd/espresso/milestone/15)
* new features: stress tensor for magnetic interactions, dihedral bonds and rigid bonds (rattle)
* magnetodynamics for DP3M
* performance improvements: fully multi-threaded FFT for single-node P3M and Ekin, multi-node asynchronous ghost communication, short-range loop force kernels optimized for different combinations of active feature, buffered and multi-threaded pressure/energy calculators, multi-threaded DipolarDirectSum, multi-threaded Monte Carlo

### 5.0.2 release update

* [milestone](https://github.com/espressomd/espresso/milestone/17)
* multiple performance improvements
* major ELCIC bugfixes

## 2026-07-21

### DPD pressure

* the DPD stress observable and DPD stress analysis functions were renamed to pressure and no longer add a negative sign
* the pressure tensor is no longer transposed; this bug didn't affect symmetric potentials

### Array-based storage

* the switch to array-based particle storage will improve scalability of LJ and P3M algorithms

## 2026-05-19

### Bugfix release 5.0.1

* bugfix release almost complete ([changelog](https://github.com/espressomd/espresso/wiki/es-501-release-notes))
* no new bug was reported on the mailing list (thread: [ESPResSo 5.0.1 code freeze](https://lists.nongnu.org/archive/html/espressomd-users/2026-05/msg00000.html))

### RSE 102 course

Link to [course material](https://github.com/RSE-102/Lecture-Material) and [course curriculum](https://campus.uni-stuttgart.de/cusonline/wbLv.wbShowLVDetail?pStpSpNr=420424).

Feedback from participants:
- teaches foundational skills to work on and collaborate on software more efficiently
- skills are transferable, e.g. pip packaging guidelines can be used to structure small projects that are not meant to be deposited on Pypi, yet might be shared with coworkers or deposited on DaRUS
- some topics like SOLID principles and containerization are extremely useful, yet easy to overlook (or impossible to discover) in a self-taught environment, i.e. one needs to actively engage with them with a worksheet to realize how valuable they are
- SOLID principles and design patterns help understand how existing codes are structured, and help write code that is more sustainable and easier to modify/extend
- the course is also useful to participants with prior experience in RSEng, because the scope is broad enough that some topics will be new
- course attendance should take place early in the Ph.D. journey, if possible at the start of the M.Sc. to really benefit from compound interest
- the reflection day is a valuable part of the course and helps overcome sources of friction when adopting new skills in one's everyday software development practice
- suggestions for improvement:
   - include agentic AI best practices ([ticket](https://github.com/RSE-102/Lecture-Material/issues/24))
   - provide installation instructions for Docker ([ticket](https://github.com/RSE-102/Lecture-Material/issues/32))
   - create branching exercises for students with different levels of proficiency (e.g. pip for beginners and vu for false beginners)
   - course communication should better reflect that M.Sc. students are eligible to attend

## 2026-04-28

* Python re-implementation of reaction methods ([#4765](https://github.com/espressomd/espresso/pull/4765))
   * enables custom acceptance criteria
* Python re-implementation of ELC and ELCIC
* OpenMP, Kokkos, and Cabana are now mandatory
* the bond loop and energy calculation kernels are now OpenMP-parallel
* 5.0.1 bugfix release in preparation ([changelog](https://github.com/espressomd/espresso/wiki/es-501-release-notes))

## 2026-03-17

### Planned color gradient feature

* re-usable building blocks in the `LBWalberlaImpl` class were moved out of the class to simplify the creation of new LB schemes
* an unthermalized two-phase color gradient scheme is currently being developed (both fluids have the same density but different viscosities)

### 5.1 release wishlist

* [milestone](https://github.com/espressomd/espresso/milestone/15)
* prioritized features:
   * make kokkos and OpenMP mandatory (they are optional in 5.0)
      * needed to improve parallel performance
      * would massively reduce number of `myconfig.hpp` features, since enabling all optional particle properties would no longer negatively impact performance
   * find drop-in replacement for Boost.MPI
      * would massively simplify installation on HPC clusters and allow packaging on Pypi
   * simplify external forces updates by machine-learned potentials
   * merge Monte Carlo Python re-implementation

## 2026-01-20

### Recent API changes in the development branch

* `Walberla` suffix was removed from all Python classes
* GPU and CPU implementations of the same feature were fused together
* before:
   * `espressomd.lb.LBFluidWalberlaGPU()`
   * `espressomd.electrokinetics.EKFFTGPU()`
   * `espressomd.electrostatics.P3MGPU()`
   * `espressomd.magnetostatics.DipolarDirectSumCpu()`
   * `espressomd.magnetostatics.DipolarDirectSumGpu()`
* after:
   * `espressomd.lb.LBFluid(gpu=True/False)`
   * `espressomd.electrokinetics.EKFFT(gpu=True/False)`
   * `espressomd.electrostatics.P3M(gpu=True/False)`
   * `espressomd.magnetostatics.DipolarDirectSum(gpu=True/False)`

### Support schedule for NumPy 1.26

* NumPy 1.26.4 was released on Feb 2024, no further release is planned in the 1.x line
* NumPy 2.x is now widely available, except in Ubuntu 24.04 (until next LTS on Apr 2026)
* we will continue supporting NumPy 1.26 in ESPResSo 5.0, but move to NumPy >= 2.2 in ESPResSo 5.1
