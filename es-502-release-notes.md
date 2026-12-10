These are the draft release notes for ESPResSo 5.0.2 ([milestone](https://github.com/espressomd/espresso/milestone/17)).

## ESPResSo 5.0.2

This release provides a number of corrections for the ESPResSo 5.0 line.
We recommend that this release be used for all production simulations.
The interface has not been changed between ESPResSo 5.0.1 and 5.0.2.
However, some bugs were discovered which can affect simulation results.
Please find the list of changes below. The numbers in brackets refer to
ticket numbers on https://github.com/espressomd/espresso

### Bug fixes

* Particle torques are no longer accidentally transformed from body frame to lab frame twice per time step when forces are not reused (#5470). The Brownian, Stokesian, and Euler propagation modes were particularly affected by this bug, although in principle all propagation modes could potentially read torques in the wrong reference frame depending on how the user would instruct the integrator to handle forces and torques on the first integration step. Likewise, the Python interface particle handle getter `p.torque_lab` could return incorrect torques depending on which propagation mode was used to integrate its equations of motion. Simulation scripts that started with all particle directors aligned along the z-axis may not necessarily have been affected by this bug, if there was a single call to `system.integrator.run()` for the entire simulation. This bug was confirmed to affect ESPResSo 4.2.2 for the Brownian rotational dynamics when virtual sites relative are present and for the Stokesian rotational dynamics.
* The multiple tau correlator `finalize()` method no longer discards compression results (#5335).
* The lattice-Boltzmann method now properly exchanges LB populations during ghost communication (#5382). A regression was introduced in release 5.0.0 that could lead to incorrect LB flux density profiles immediately after updating a LB node density from the Python interface.
* The LB thermostat now properly rescales the particle coupling force when the MD time step and LB time step are different (#5473).
* The LB checkpointing mechanism now properly restores LB velocities (#5479). A regression was introduced in release 5.0.0 that could lead to incorrect velocity interpolation for particle coupling, LB boundaries, and Lees-Edwards, when reloading from a checkpoint file.
* LB with Lees-Edwards now properly sanitizes the user-provided shear direction (#5481).
* FENE bonds compressed beyond their limit now raise an exception during energy calculation (#5352).
* Zero-length vectors are now properly handled during vector normalization (#5349). The old behavior would lead to divisions by zero in the thermalized Stoner–Wohlfarth model for magnetodynamics.
* Mass-related analysis functions now raise an exception when no particle is found (#5372).
* ParticleSlice objects initialized with unsorted pids now return particle properties in the requested order, rather than in ascending order (#5336).
* The DPD pressure tensor now includes the noise contribution (#5332). The DPD noise contribution was missing since release 4.1.0.
* The DPD stress tensor was replaced with the DPD pressure tensor: `system.analysis.dpd_stress()` was removed in favor of `system.analysis.dpd_pressure()` and `espressomd.observables.DPDStress` was removed in favor of `espressomd.observables.DPDPressure` (#5398). The removed features were returning the negative of the transpose of the pressure tensor.
* DPD force calculation is now skipped in excluded pairs (#5343).
* Excluded particle pairs now work again in the ghost layer (#5334). The regression was introduced in release 5.0.0.
* The `DipolarP3M` solver now requires a `prefactor` argument (#5378).
* The `DipolarDirectSum` solver now raises an exception when a GPU is requested but feature `CUDA` was not compiled in (#5363).
* The ELCIC method now assigns mirror forces to the correct particles (#5424).
* The ELCIC method is no longer compatible with GPU solvers (#5409). It was never implemented for the GPU, but was accidentally made available for GPU in the Python interface of release 4.2.0. When enabled on a GPU solver, it would silently skip image charges.
* The integrator now always recalculates forces when argument `recalc_forces=True` is given (#5350).
* The `tune_skin()` parameters now undergo sanity checks (#5356).
* The `SpheroCylinder` shape no longer generates random constraint distances and forces when the `direction` argument is missing (#5344).
* The `Torus` shape no longer random or NaN distances and forces when a particle lies on the torus symmetry axis, torus surface, or torus core circle (#5346).
* hdf5 files can now write particle charges and forces independently of each other (#5366). Previously, selecting the forces would automatically select charges too, and vice-versa. The regression was introduced in March 2022 and affected all versions since the 4.2.0 release.
* hdf5 1D time series no longer feature a spurious null entry in the first time step (#5342).
* hdf5 files can now be properly closed when calling the `H5md.close()` method (#5415). This fixes a bug introduced in release 5.0.0, where the `close()` method did not actually close the file, but instead waited on the `H5md` instance to expire in Python. This could occasionally lead to confusing error messages when attempting to read the file from another `H5md` instance when the first `H5md` instance was still alive.
* EK species added to an EK container must now have the same tau (#5383).
* LB node populations must now be exactly 19 values (#5384).
* `LBVelocityProfile` optional defaults are no longer ignored (#5375).
* LB particle coupling now gracefully handles ghost particles pointing to deleted particles (#5406). Release 5.0.0 introduced a regression that could potentially cause a simulation to crash if a particle was deleted and then coupled to a LB fluid.
* LB particle coupling now properly rescales the coupling force when tau is an integer multiple of the MD time step, i.e. when there are multiple MD time steps per LB time step (#5473).
* `system.change_volume_and_rescale_particles("xyz")` now computes the scaling factor for each dimension independently instead of assuming a cubic box, instead of silently corrupting y/z particle positions in rectangular boxes (#5337).
* `system.analysis.angular_momentum()` and `system.analysis.center_of_mass()` now accept `p_type=-1` as a sentinel value to select all non-virtual particles (#5373).
* The cluster analysis `fractal_dimension()` method now generates a clear error message when argument `dr` is missing (#5374).
* Calculating the fractal dimension of a degenerate cluster now raises an exception (#5370).
* `GlueToSurface` now validates the arity of parameters `bond_centers` and `bond_vs`, for consistency with `BindAtPointOfCollision` and `BindCenters` (#5367).
* All `BreakageSpec` parameters are now required (#5368). Since release 4.2.0, parameter `defaulting breakage_length` would default to 0 when no value was provided by the user, and the method would automatically break all bonds of the specified type on the first integration step.
* A bug in the bond breakage "none" specification was fixed (#5364).
* `system.analysis.calc_rh()` now reject chains shorter than 2 beads (#5371).
* Accumulators now require `delta_N` to be greater than zero (#5358).
* `PairwiseDistances` and `ContactTimes` now work with MPI (#5338).
* The `EnergyCriterion` cut-off argument is now mandatory (#5362). Previously, the argument would default to zero if omitted.
* Tabulated potentials now support constant potentials with a single bin (#5369).
* Checkpointing now works for systems without a time step (#5365).
* The reaction algorithms exhaustive O(N) exclusion-range check (`search_algorithm="order_n"`, the default) now also works when the exclusion radius is larger than the ghost layer (#5386).
* Reaction algorithms method `change_reaction_constant()` now properly parses the `reaction_id` argument (#5339).
* Reaction algorithms method `set_cylindrical_constraint_in_z_direction()` now properly documents its arguments (#5376).
* Missing per-type particle radii in Stokesian Dynamics now raise an exception instead of triggering a MPI deadlock (#5359).
* Duplicate particle types in the Galilei `ComFixed` feature now longer lead to a segmentation fault (#5361). The `system.comfixed.types` getter now returns sorted entries, instead of entries in random order.
* The soft-sphere potential now properly handles pathological cases that arise when particles overlap (#5355).
* The ZnDraw visualizer forces data exchange was fixed (#5435).

### Improved functionality

* The ELCIC method for non-neutral systems no longer has any restriction on the choice of parameters (#5409).

### Improved performance

* Reaction-based Monte Carlo methods are now 13% faster with 1 MPI rank and 1 OpenMP thread, and 7% faster with 2 threads (#5413).

### Improved documentation

* It is now possible to show the docstring of bound C++ methods in Jupyter notebooks with Shift+Tab, and in Python interpreters via the `help()` function (#5413). In previous releases, their docstrings were empty.
* A sign error in the LJ tutorial long-range correction formula was fixed (#5438).
* The DPD non-bonded interaction documentation was completely rewritten (#5482).
* The performance and memory usage implications of choosing large particle types are now documented (#5482).

### Under the hood changes

* Support for the nvc toolchain as C compiler and the nvc++ and nvcc toolchains as C++ host compilers was improved (#5394).
* Support for the Clang 22 and nvcc 13.4 toolchains was improved (#5432).
* Support for Open MPI 5.0, CMake 4.0, ASAN, and LSAN was improved (#5458).
* Relocatable device code and separable CUDA compilation are no longer enabled by default by the CMake project (#5394).
* CMake option `ESPRESSO_CMAKE_CUDA_ARCHITECTURES` was removed in favor of the standard `CMAKE_CUDA_ARCHITECTURES` (#5486).
* Deprecated C++20 features were removed to allow building the project in C++26 mode (#5397).
* The Caliper and NLopt version requirements were increased (#5394, #5397).
* The `check` CMake target was redesigned to avoid core oversubscription when using the Ninja build system (#5484).