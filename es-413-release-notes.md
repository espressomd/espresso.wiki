These are the draft release notes for ESPResSo 4.1.3. The candidate branch is currently in [jngrad/espresso:4.1.3rc](https://github.com/jngrad/espresso/tree/4.1.3rc).

We are pleased to announce the release of ESPResSo 4.1.3. 
This release provides a number of corrections for ESPResSo 4.1.
We recommend that this release be used for all production simulations.
The interface has not been changed between ESPResSo 4.1.2 and 4.1.3.
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on https://github.com/espressomd/espresso


Feature configuration at compile time

* The number of features which need to be defined at compile time in
  myconfig.hpp has been reduced. Features without performance impact
  are now always present. These are:

   * ``OIF_LOCAL_FORCES``
   * ``OIF_GLOBAL_FORCES``

General corrections and improvements:

* Many bonded interactions were not considered in the bond cutoff calculation: umbrella, OIF local, OIF global, IBM tribend, IBM volcons, angle harmonic, angle cosine, angle cossquare, tabulated angle, bonded Coulomb, subtracted bonded Coulomb, subtracted LJ, quartic, harmonic dumbbell. This can lead to sub-optimal skin values when such bonds are used with an inter-particle distance that is longer than other bonded (FENE, harmonic bond, rigid bond, thermalized distance, tabulated bond, tabulated dihedral, dihedral, IBM triel), non-bonded (LJ, Morse, Buckingham, etc.) and long-range (electrostatics, magnetostatics) interactions used in the same system. All bonded interactions are now considered in the cutoff calculation (#3443).

* Fix a bug in a rotation function that resulted in improper treatment of any rotation axis with norm different from unity (#3559); all observable classes inheriting from `CylindricalProfile` are affected

* Add support for the newly released ROCm 3.0 platform (#3386)

* Add missing `LENNARD_JONES` feature guards in Python tests (#3403)

* Fix a compatibility issue with `pint` 0.10.1 in tutorial 12 - constant pH (#3423)

* Rewrite the linear polymer position generator, which was inefficient and frequently rejected valid positions (#3402, #3484, #3491)

* Object-in-fluid bugfixes have been backported from the OIF development branch; in particular, the bending force between two triangles is now torque-free (#3385)

* Fix an `IndexError` when running `espressomd.system.System.number_of_particles()` without a value for the argument `type` (#3496, #3494) and fix the range check (#3536)

* Fix a `NameError` when running `system.analysis.rdf()` without a value for the argument `r_max` (#3496, #3494)

* Fix a `NameError` raised by the OpenGL visualizer when drawing bonds in periodic images of the unit cell (#3511)

* Correctly calculate the orientation of bonds cut by the faces of the simulation box in the OpenGL visualizer (#3511)

* Fix a memory leak in the OpenGL visualizer when drawing shapes containing cylindrical elements (`Cylinder`, `SpheroCylinder`, `SimplePore`, `Slitpore`) and when drawing bonds between particles (#3533)

* Fix a few non-functional Python tests (#3419)

Documentation and tutorials corrections and improvements:

* Fix paragraph formatting in Jupyter notebooks and update Sphinx bibliography (#3395).

* The Sphinx documentation generation doesn't run in parallel any longer due to plugin `sphinxcontrib.bibtex` throwing a warning when executed with more than one thread in Sphinx v2.3.1 (#3393). The slowdown is not significant (less than a second).

* Fix a compatibility issue with Sphinx 2.4.0 (#3480)

* Clarify the quaternion formalism used in ESPResSo (#3392)

* The `p3m.py` sample showcased an incorrect usage of the ELC actor (the gap region was missing). The actor was removed and a new, stand-alone sample `visualization_elc.py` was created (#3468)

* Correct errors in the documentation of the constructor parameters for shape classes `Cylinder`, `SpheroCylinder`, `Rhomboid` (#3567) and for class `System` (#3542)

Build system and platform-related corrections and improvements:

* The benchmarks can now be run with any MPI library supported by ESPResSo (#3412)

* Fix a deprecation warning from the `collections.abc` that will become an error in the upcoming Python 3.9 interpreter (#3568)

Improved testing:

* Fix a tolerance value that was incorrectly divided by 100, causing unit tests to fail on i586 architectures (#3427)

* Add a test for the ``Utils::get_n_triangle`` function used in OIF (#3391)

* Add a test for sample `visualization_constraints.py` (#3533)

* The LB checkpointing argument `binary` now takes a boolean value (#3541); integers are implicitly cast to boolean values
