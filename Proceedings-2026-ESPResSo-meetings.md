# Proceedings of the 2026 ESPResSo meetings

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
