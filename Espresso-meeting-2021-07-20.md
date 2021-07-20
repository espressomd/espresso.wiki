# Summer school program

* upload program on CECAM

# Tutorials

* create a visualization tutorial for Paraview and VMD
* review the constant pH refactor and tutorial (@jngrad)
* the LJ and Langevin tutorials still need some work

# MPI discussion follow-up

* the current custom MPI infrastructure is difficult to maintain and has a lot of code (especially for managing ghost communication)
* OpenMP would benefit from shared memory architectures, but only on a single node
* kokkos could be used to abstract the communication logic and memory layout