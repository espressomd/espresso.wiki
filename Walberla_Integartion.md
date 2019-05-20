# Todo: setter/getter implementation

in src/core/grid_based_algorithms/lb_interface.cpp.
Calls to the  LbWalberla class that can be answered on the head node can be done directly via
```
lb_walberla()->get_agrid()
```

Getters/setters that need to run on all mpi ranks are defined in lb_walberla_interface.cpp/hpp.


# List of functions in lb_interface to implement and expected behaavior:

- const Utils::Vector6d lb_lbfluid_get_stress(); Todo
- const Utils::Vector6d lb_lbnode_get_pi(const Utils::Vector3i &ind); Todo
- const Utils::Vector6d lb_lbnode_get_pi_neq(const Utils::Vector3i &ind); Todo
- double lb_lbfluid_get_lattice_speed(); Todo, maybe just works
- double lb_lbfluid_get_viscosity(); Todo
- double lb_lbfluid_get_density(); Todo
- const Utils::Vector3d lb_lbfluid_get_ext_force_density(); Todo
- Utils::Vector3d lb_lbfluid_calc_fluid_momentum(); Todo
- void lb_lbfluid_load_checkpoint(const std::string &filename, int binary); Todo
- void lb_lbfluid_print_boundary(const std::string &filename); Todo
- void lb_lbfluid_print_velocity(const std::string &filename); Todo
- void lb_lbfluid_print_vtk_boundary(const std::string &filename); Todo
- void lb_lbfluid_print_vtk_velocity(...) Todo
- void lb_lbfluid_save_checkpoint(const std::string &filename, int binary); Todo
- double lb_lbfluid_get_bulk_viscosity(); Todo
- double lb_lbfluid_get_gamma_even(); Todo
- double lb_lbfluid_get_kT(); Todo
- uint64_t lb_lbfluid_get_rng_state(); Todo
- void lb_lbfluid_set_bulk_viscosity(double p_bulk_visc); Todo
- void lb_lbfluid_set_ext_force_density(const Utils::Vector3d &force_density); Todo
- void lb_lbfluid_set_gamma_even(double p_gamma_even); Todo
- void lb_lbfluid_set_gamma_odd(double p_gamma_odd); Todo
- void lb_lbfluid_set_rng_state(uint64_t counter); Todo
- void lb_lbfluid_set_viscosity(double p_visc); Todo
- void lb_lbfluid_set_kT(double kT); Todo. No thermalization yet.

## Done, but not tested
- int lb_lbnode_get_boundary(const Utils::Vector3i &ind);

## Done
- ActiveLB lb_lbfluid_get_lattice_switch(); Done
- bool lb_lbnode_is_index_valid(const Utils::Vector3i &ind); Done
- const Utils::Vector3d lb_lbnode_get_velocity(const Utils::Vector3i &ind); Done
- double lb_lbfluid_get_agrid(); Done
- double lb_lbfluid_get_tau(); Done
- void lb_lbfluid_set_lattice_switch(ActiveLB local_lattice_switch); Done
- void lb_lbnode_set_velocity(...) Done
- const Utils::Vector19d lb_lbnode_get_pop(const Utils::Vector3i &ind); Done
- void lb_lbnode_set_pop(const Utils::Vector3i &ind); Done
- double lb_lbnode_get_density(const Utils::Vector3i &ind); Done
- void lb_lbnode_set_density(const Utils::Vector3i &ind, double density); Todo


## Not needed:
- const Lattice &lb_lbfluid_get_lattice(); No implementation (lb cpu specific)
- void lb_lbfluid_init() No implementation. Works differently for Walberla
- void lb_lbfluid_invalidate_particle_allocation(); Not needed
- void lb_lbfluid_on_lb_params_change(LBParam field); Todo, probably not needed
- void lb_lbfluid_reinit_fluid(); No implementation
- void lb_lbfluid_reinit_parameters(); No implementation
- void lb_lbfluid_set_agrid(double p_agrid); Specified at construction
- void lb_lbfluid_set_density(double p_dens); Specified at construction
- void lb_lbfluid_set_tau(double p_tau); No implementation. Specified at construction for LbWalberla
