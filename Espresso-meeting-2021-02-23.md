# waLBerla moving boundaries

* coupled fluid-particle simulation: velocity boundary condition for LB, hydrodynamic force on particles
* map ESPResSo virtual sites (VS) to waLBerla physics engine (PE) particles
* raspberries with many VS can be replaced by a single VS at the center of a moving sphere/ellipsoid/cylinder using PE

# Propagation refactoring

* ticket: [#4015](https://github.com/espressomd/espresso/issues/4015)
* make a clear division between Hamiltonian and numerical solver
* consider replacing "integrator + thermostat" by "equation of motion"
   * e.g. "velocity Verlet + Langevin thermostat" -> "Langevin Dynamics"
   * at the moment, most thermostats in ESPResSo can only be coupled to a single integrator
* use propagator kernels
* separate translation propagation from rotation propagation
   * e.g. NpT velocity Verlet for translation and Langevin Dynamics for rotation (NpT currently doesn't propagate rotation)
   * allow Langevin Dynamics for most particles and LB for inertialess tracers (currently not possible)
* challenges:
   * some are single particle functions (e.g. velocity Verlet), some are collective (Stokesian)
   * most propagators can easily be split in translation and rotation, but Stokesian does both simultaneously
   * VS and RATTLE need to be integrated

# Coding day

* organize an online coding day