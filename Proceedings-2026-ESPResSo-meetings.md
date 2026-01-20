# Proceedings of the 2026 ESPResSo meetings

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
