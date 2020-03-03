These are the draft release notes for ESPResSo 4.2


ESPResSo 4.2
============
This is a feature release, i.e., new functionality is added to ESPResSo.

Changed requirements
--------------------

* LaTeX is no longer a requirement (#3256, #3395)


Added functionality and documentation
-------------------------------------

* Brownian Dynamics simulations can be carried out with the newly added Brownian integrator and Brownian thermostat (#1842)

* Scientific publications referenced in comment lines in the core have been converted to BibTeX citations and moved to doxygen blocks to make them more accessible (#3304)

Feature configuration at compile time
-------------------------------------


Interface changes
-----------------

* The NPT thermostat now uses the Philox random number generator and requires a random seed on first instantiation (#3444).

* The ESPResSo System global Mersenne Twister RNG was removed (#3482). All thermostats are now Philox-based. Local Mersenne Twister RNGs are still used in the linear polymer position generator (now with proper warmup) and in the `ReactionAlgorithm` class.

* The polymer setup code was moved from the core to Python (#3477). The `espressomd.polymer.positions()` function was renamed to `espressomd.polymer.linear_polymer_positions()` and the `espressomd.diamond.Diamond` class was converted to function `espressomd.polymer.setup_diamond_polymer()`. For diamond polymers, counter-ions must now be added manually by the user.

* It is no longer necessary to manually reshape the output of Observable objects. The Observable classes now return multi-dimensional numpy arrays and the documentation clearly indicates the shape and size of the calculated data (#3560).

* The observable `ComForce` was renamed to `TotalForce`, to reflect in the name what it actually calculates (#3370).


Changed and removed functionality
---------------------------------

* The active matter tutorial was converted into a Jupyter notebook (#3395)

* The reaction ensemble tutorial deprecated in 4.1.1 was removed (#3256)

* The `PdbParser` feature deprecated in 4.1.1 was removed (#3257)

* The `ENGINE` shear torque calculation feature deprecated in 4.1.1 was removed (#3277)

* The `MEMBRANE_COLLISION` and `OifOutDirection` features were removed (#3418)

* The unused and untested MD Metadynamics feature was removed (#3563)

* The `minimize_energy` member of the `System` class was removed (#3390). The steepest descent algorithm can still be set up with the `integrator.set_steepest_descent()` method, which is now the preferred method. To facilitate the porting of old scripts, a function `espressomd.minimize_energy.steepest_descent()` is provided that takes an espresso system as first argument, followed by the steepest descent parameters. The future of that function is unclear.

* The broken analysis function `cylindrical_average` was removed in favor of the tested observable `CylindricalDensityProfile` (#3450).

* The MMM2D electrostatics feature was removed (#3340). Electrostatics in slab geometries can still be achieved by ELC, with significantly better performance.

* The layered cell system was removed (#3512)

Performance enhancements
------------------------


Bug fixes
---------


New tutorials
-------------


Under the hood changes
----------------------

* The Python code is now checked with Pylint to prevent the introduction of unused code and dangerous anti-patterns (#3293, #3203)

* The `Particle` struct was moved to a dedicated header file `Particle.hpp` to break dependencies in the core (#3251, #3164).

* The Python `Integrator` class was split in multiple classes, one for each integrator, with a structure similar to Actors and Interactions (#3390). This layout better reflects the structure of integrators in the core and will   make it easier to include new integrators in the future. This change doesn't break the API.

* Refactored ghost communication (#3216, #3399)

* Thermostats are now fully object-oriented in the core to reduce code duplication (#3438, #3444, #3461)

* The Python tests now use specialized assertions to generate more helpful error messages (#3419)

* The CMake logic for tutorials has been simplified (#3486)

* The Cython interface was thoroughly cleaned up from unused imports (#3496, #3510)