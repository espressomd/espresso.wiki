These are the draft release notes for ESPResSo 4.2


ESPResSo 4.2
============
This is a feature release, i.e., new functionality is added to ESPResSo.

Changed requirements
--------------------


Added functionality and documentation
-------------------------------------


Feature configuration at compile time
-------------------------------------


Interface changes
-----------------


Changed and removed functionality
---------------------------------

* The PdbParser feature was removed (#3257)

* The ENGINE shear torque calculation feature was removed (#3277)

* The reaction ensemble tutorial was removed (#3184)


Performance enhancements
------------------------


Bug fixes
---------


New tutorials
-------------


Under the hood changes
----------------------

* The Python code is now checked with Pylint to prevent the introduction of unused code and dangerous anti-patterns (#3293)

* The `Particle` struct was moved to a dedicated header file `Particle.hpp` to break dependencies in the core (#3251, #3164).
