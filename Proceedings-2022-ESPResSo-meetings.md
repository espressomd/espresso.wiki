# Proceedings of the 2022 ESPResSo meetings

## 2022-02-08

### Refactoring actors as ScriptInterface classes

* required to remove global variables in the core
* required to replace Cython files by Python files
* progress:
   * reaction ensemble: 90% completed (Pablo, JN)
   * magnetostatics: 80% completed (JN)
   * electrostatics: just started (JN)
   * lattice-Boltzmann: 100% complete in the walberla branch (Rudolf, JN)
   * electrokinetics: python interface in progress (Alex)

### Coding day progress report

* DomainDecomposition renamed to RegularDecomposition
* Particle property getters implementation (ready for review)
   * pre-requisite for octree decomposition (MD load balancing)
* walberla progress
   * GPU kernels implemented, macroscopic value accessors still missing
   * Lees-Edwards prototype mostly complete in the walberla bridge, next steps:
      * merge the MD part of Lees-Edwards into the python branch
      * then merge LB part of Lees-Edwards in the walberla branch
   * electrokinetics: reaction kernels to be implemented

## 2022-01-18

### Format of the 2022 school

* current plan is to hold the event onsite
   * postpone decision on alternative formats (online or hybrid)
* if onsite: allow for small? online group for participants from further away (6-7 persons per tutor)
   - maybe make one "beginners"-group
   - maybe two different groups with different levels
      - formulation on what we expect from the "expert" level

### Coding day

* Friday, February 4th

### Re-organization of the particle storage

* rework particle storage such that "hot" properties are stored in a cache line
* Rudolf worked on a prototype with different particle types:
   1. current `Particle` struct from ESPResSo 4.2-dev (poor performance)
   2. flat particle struct with reordered properties to optimize padding (better performance)
   3. particle-pool where the particle only has an index to a struct-of-arrays (SoA) structure (best performance)
* next step: start with abstracting particle-property access (should be done anyhow)
* Rudolf will continue to tinker -> Cell-system resorts need to be reflected in the SoA

### Lees-Edwards

* now correctly implemented in waLBerla
* next step is to integrate it in the ESPResSo waLBerla bridge