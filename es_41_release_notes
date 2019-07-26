These are the draft release notes for Espresso 4.1
Work in progress as of Jul 24th.


Changed requirements
--------------------
* Python 2 support has been dropped. Espresso now requires Python 3. For additional information, please see  https://github.com/espressomd/espresso/wiki/python_2_3_transition

* Espresso now needs a C++14-capable compiler, such as GCC 4.9 or later and Clang 4 and later. 

* It is discouraged to use Espresso with Boost versions below 1.67.

* The distance between a shape (such as sphere) and a position can now be queried via shape.calc_distance(). 

Added functionality and documentation
-------------------------------------
* The lattice nodes of a lattice-Boltzmann fluid can now be iterated using LBFluid.nodes()

* A tutorial on magnetic fluids has been added

* The stress created by the dissipative particle dynamics interaction (DPD) can now be obtinaed via the DPDStess observable

* A torus shape has been added

* Two new accumulators for observables have been added: MeanVarianceCalculator and TimeSeries

* An ElectricPlaneWave constraint was added

* Experimental support for AMD GPUs via HIP. The future of this feature is unclear. Please do not base hardware buying decisions on its presence.

* Visualization of slit pores in the OpenGl visualizer

* A Weeks-Chanlder-Anderson short range potential has been added (WCA)


Feature configuration at compile time
-------------------------------------
* The number of features which need to be defined at compile time in myconfig.hpp has been reduced.

* The default feature configuration applied when no myconfig.hpp is present has been extended significantly. In particular, all tutorials can now be run with the default featuer configuration.

changed and removed functionality
---------------------------------
* The remove_total_momentum() method for lattice-Boltzmann fluids has been remoed. The overall velocity of a fluid can be changed using the lb_fluid.nodes() iterator.

* The CATALYTIC_REACTIONS feature has been removed

* The method for creating a polymer has been replaced. esperssomd.polymer.positions() can now be used to obtain particle positions for one or more polymer chains.

* It is now ensured that the boundary velocity  on lattice-Boltzmann boundaries is below the speed of sound.

* Checkpointing has been added for the electrokinetics method

* The global random number seed has been replaced by method specific ones. These are specified when activating the relevant feature such as the Langevin thermostat.

* The random number generator has been switched to Philox.

Performance enhancements
------------------------
* Speedup in the short-range force calculation in situations where the short range cutoff varies strongly for different pairs of particles, e.g., in a bidisperse fluid

* Speedup in particle resorting triggered when particles have moved by more than a skin

* Significantly faster back-transfer of particle forces from GPU-based methods such as the GPU implementations of lattice Boltzmann and P3M.

Bug fixes
---------
* Lattice-Boltzmann boundaries, constraints and auto_update_accumulators are now included in checkpointing (2915)

* Collision detection is now checkpointed (#2342)

* The rhomboid shape was fixed (#2756)

* Deadlocks on certain GPUs have been resolved for the dipolar Barnes-Hut method (#2719)

* The visualization of dihedrals has been fixed (#2677)

Under the hood changes
----------------------
* Automated testing has been enhanced. It now also includes samples and tutorials. The overall test coverage for the simulation core has increas by ~12% since Espresso 4.0.2.

* The CPU LB and LB-particle couling have been refactored.

* Particle resorting has been simplified and sped-up

* The MPI callback mechanism has been simplified. Furthermroe, reduction operations such as summing values from all MPI ranks can now be performed.

* Nearly all manual memory management and C-style arrays have been removed

* The rotation-related code has been simplified

* Long-ranged electrostatic and magnetostatic methods now have a common interface

* The CMake build system has been refactored and dependencies between different parts of the code have been made clear

