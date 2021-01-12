# Which GPU features should be kept in the waLBerla release?
- P3M: keep
- MMM1D: keep
- DDS: drop if the MPI-parallel version is fast enough
- Barnes-Hut: remove due to maintainability issues

# Coding day summary

merged:
- matrix vector operations with Boost (#4034)
- list of actors cannot be cleared (#4033)
- remove strcat_alloc() (#4020)
- throw if particles enter ELC gap region (#4009)
- save particle state in a dict (#3916)
- central chapter for thermostats and integrators (#3913)
- improve error message in number_of_particles_with_type() (#3908)
- rotational diffusion test fails with Brownian Dynamics (#3875)

partially fixed:
- make particle id less prominent in docs (#4029)

awaiting review:
- unite BROWNIAN_PER_PARTICLE and LANGEVIN_PER_PARTICLE (#4008)

started:
- waLBerla initialization with viscosities and relaxation rates (#4028)
- add orientation to cylindrical Observables (#4023)
   - LB observables are undocumented and unintuitive, should be renamed and patched
- split LB tutorial into LB, polymer and Langevin simulation tutorials (#3939)
   - LB: Poiseuille flow
   - Langevin: monomer diffusion (use MSD and GK), show Maxwell distribution
   - polymer: Flory theory, Rouse and Kirkwood-Zimm diffusion using Langevin resp. hydrodynamics

unassigned:
- doxygen documentation for Quaternion and Matrix (#4048)
- investigate switching integrator per particle (#4015)
- installation instructions for Windows Subsystem for Linux (#3094)

# Computing infrastructure

- latest NVIDIA driver update 450.102.04 blocked condor jobs and blocked CI
- the `nvidia/cuda:11.0-devel-ubuntu20.04` Docker image doesn't work properly anymore, the issue comes from the `compat` shared libraries