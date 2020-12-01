# Proposed changes to the core

* split forces from the Particle struct ([#4016](https://github.com/espressomd/espresso/issues/4016))
   * forces/torques are observables derived from the Particle state
   * can be store elsewhere, possibly in multiple places that are then combined with a reduction
   * helps with parallelization, e.g. shared memory parallelization on NUMA architectures
* integrator per particle ([#4015](https://github.com/espressomd/espresso/issues/4015))
   * currently, cannot combine e.g. inertialess tracers with other types of virtual sites
   * currently, Verlet list update code is duplicated in all integrators
* remove per-particle temperature ([#4008](https://github.com/espressomd/espresso/issues/4008))
   * not used for physics simulations

# Meet the devs video conference calls

* community calls once per month to meet with the user base and have discussions about the future of ESPResSo
* this replaces sending a delegate on-site

# WaLBerla integration

* particle coupling with thermalization is still problematic
   * look for UB with UBSAN (the thermalized fluid is not deterministic)
* EK needs to be added

# Coding day

* for participants already working physically at the ICP: possibility to meet in person in the CIP pool and seminar room
* otherwise join remotely using Zoom via breakout rooms