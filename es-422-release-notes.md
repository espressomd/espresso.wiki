These are the draft release notes for ESPResSo 4.2.2

ESPResSo 4.2.2
==============

This release provides a number of corrections for the ESPResSo 4.2 line.

Added functionality
-------------------

Changed requirements
--------------------

Improved documentation
----------------------

Interface changes
-----------------

Removed functionality
---------------------

Improved testing
----------------

Bug fixes
---------

* Inertialess tracers are now integrated along the z-axis (#4714). The regression was introduced in February 2022 and affected the 4.2 branch of ESPResSo.

* Inertialess tracers now throw an exception when attempting to use LB GPU with 2 or more MPI ranks (#4714). Before, tracers on non-root MPI ranks would be silently ignored by the CUDA kernels, and would have a constant velocity, either 0 if the particle never visited the fluid domain on the root rank, or the last known velocity if the particle was once on the root rank. This bug affected all ESPResSo versions.

* Restrictions on the number of MPI ranks have been lifted from the checkpointing mechanism (#4724). It is now possible to use checkpointing again in MPI-parallel simulations when the system contains LB boundaries or `Union` shape-based constraints. These restrictions had been introduced in 4.2.0 for technical reasons that have since been resolved.

* The OpenGL visualizer now extracts the correct non-bonded potential parameter `sigma` when feature `WCA` is compiled in but `LENNARD_JONES` isn't (#4720). The regression was introduced in 4.2.1.

Under the hood changes
----------------------

* Several Clang 16 and GCC 13 compiler diagnostics have been addressed (#4715).

* A non-critical GCC C++20 deprecation warning in Cython-generated code was disabled (#4725)

* Add support for setuptools version 67.3.0 and above (#4709)

* CI pipeline URLs have been fixed (#4736)