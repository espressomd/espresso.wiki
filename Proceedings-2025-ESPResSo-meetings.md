# Proceedings of the 2025 ESPResSo meetings

## 2025-12-09

### P3M improvements

* P3M algorithm now implements real-to-complex FFT
   * the grid in Fourier space is almost twice as small, which speeds up long-range energy/force/pressure calculation
   * 25% speed-up on 1 core, for larger core counts the speed-up is not consistent (see second figure in [5204 (comment)](https://github.com/espressomd/espresso/pull/5204#issuecomment-3580860540), axes are logarithmic)
   * the parallel efficiency decreased since the data point for the 1 core case is used as the baseline
* serial code in the charge assignment and force assignment functions was ported to OpenMP to leverage shared memory parallelism
   * enabled with CMake option `-D ESPRESSO_BUILD_WITH_SHARED_MEMORY_PARALLELISM=ON`

### New virtual sites implementations

#### Stoner-Wohlfarth method

* new method for magnetodynamics ([#5188](https://github.com/espressomd/espresso/pull/5188))
* dipole moment can now be decoupled from the quaternion
* Néel relaxation is now available

#### Center of mass virtual sites

* one can now create interactions with the center of mass of a molecule; forces are redistributed from the virtual site to all particles in molecule ([#5199](https://github.com/espressomd/espresso/pull/5199))

## 2025-11-18

### Performance-portable libraries

* compilation issues solved for the CrayClang compiler toolchain ([#5201](https://github.com/espressomd/espresso/pull/5201))
* heFFTe integration is progressing well ([#5189](https://github.com/espressomd/espresso/pull/5189)), but performance bottlenecks are still present

## 2025-10-28

### Boltzmann inversion tutorial

* part 1: simulation with charged colloids and explicit ions, compute RDF and Boltzmann invert it
* part 2: use inverse distribution to create an effective potential between neutral colloids and no ions

### Support for GitPod integration

* removing GitPod support due to lack of users, as measured internally and from summer school participants feedback
* similar functionality can be obtained via [GitHub codespaces](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces)

### Summer school feedback

* participants feedback similar to previous years, more spread out due to the larger audience
* the machine-learning flavor of this year's iteration was well-received
* organization aspects:
   * tutorials were delivered and reviewed late and couldn't be integrated into the main branch of ESPResSo in time for the school, and thus didn't make it into the Binder instance
   * feedback from Christian: for next year, set September 1st as the deadline for tutorials, and use the weekly group seminar to get periodic updates from all tutorial authors and reviewers before the deadline

## 2025-09-16

### Summer school tutorials

* SwarmRL: confirmed to work on the computer pool
* MLIPs: tutorial mostly complete, needs some polishing
* chemical space exploration: all dependencies were installed
* LJ and polymers: ESPResSo ASE interface to ZnDraw needs a new flag to control periodic images ([#5171](https://github.com/espressomd/espresso/pull/5171))

## 2025-08-26

### Particle data performance improvement for ASE

* particle slice access went from 35.4 ms/loop to 4.7 ms/loop for 1000 particles
* this is now relatively fast enough for a tutorial
* further performance improvements will need to be done at the C++ level

### Electrokinetics on GPU

* FFT on GPU achieved with heFFTe
* double precision has a factor 2.5 slow-down compared to single-precision
* GPU implementation is about 5 times faster than the CPU implementation

## 2025-08-12

### New exceptions API

* sometimes an exception in the core cannot be safely propagated to the Python interface without leaving the ESPResSo system in an invalid state
* such exceptions are queued in the core and then output to stderr at the Python level, with only the first message being transformed into a Python exception
* this leads to poor user experience, since fixing the Python exception is only the first step: one also has to fix all error messages that were printed to stderr, otherwise even more cryptic errors will appear at the next integration step
* when this situation happens, it is almost always necessary to restart the simulation in a fresh Python session
* an [ExceptionGroup](https://docs.python.org/3.12/library/exceptions.html#exception-groups) is the pythonic way of handling such situations
   * the number of errors printed to the terminal depends on an implementation-defined constant
   * the associated clause is [except\*](https://docs.python.org/3.12/reference/compound_stmts.html#except-star)
   * novice Python users might not know about this clause, but they are also not supposed to attempt to fix such a runtime error and should restart the simulation
   * the only individuals who should attempt to fix such an exception group are developers of the feature that triggers the runtime error (e.g. in a unit test)
   * `unittest` doesn't natively support `ExceptionGroup` at the time of writing (see feature request [python/cpython#137311](https://github.com/python/cpython/issues/137311))

**old behavior**

```
$ ./pypresso mwe.py
ERROR: Particle 65 moved more than one local box length in one timestep
ERROR: Particle 64 moved more than one local box length in one timestep
ERROR: Particle 44 moved more than one local box length in one timestep
ERROR: Particle 35 moved more than one local box length in one timestep
ERROR: Particle 85 moved more than one local box length in one timestep
ERROR: Particle 17 moved more than one local box length in one timestep
ERROR: Particle 12 moved more than one local box length in one timestep
Traceback (most recent call last):
  File "mwe.py", line 53, in <module>
    system.thermostat.set_npt(kT=1.0, gamma0=0.1, gammav=1e-3, seed=42)
  File "script_interface.pyx", line 488, in espressomd.script_interface.ScriptInterfaceHelper.generate_caller.template_method
  File "script_interface.pyx", line 179, in espressomd.script_interface.PScriptInterface.call_method
  File "utils.pyx", line 213, in espressomd.utils.handle_errors
Exception: while calling method set_npt(): ERROR: your choice of piston=0.0001,
dt=0.01, p_epsilon=-1.66385 just caused the volume to become negative, decrease dt
```

Here fixing the box length is not sufficient: one also has to delete all particles, because their image box has become undefined. However, one cannot resize a box as long as particles are present, and one cannot delete particles when the box size is not positive. This is a soft lock and expert knowledge of the cell structure is required to safely resolve this error.

**proposed new behavior**

```
$ ./pypresso mwe.py
  + Exception Group Traceback (most recent call last):
  |   File "mwe.py", line 53, in <module>
  |     system.thermostat.set_npt(kT=1.0, gamma0=0.1, gammav=1e-3, seed=42)
  |   File "script_interface.pyx", line 488, in espressomd.script_interface.ScriptInterfaceHelper.generate_caller.template_method
  |   File "script_interface.pyx", line 179, in espressomd.script_interface.PScriptInterface.call_method
  |   File "utils.pyx", line 226, in espressomd.utils.handle_errors
  | ExceptionGroup: Raised while calling method set_npt() (101 sub-exceptions)
  +-+---------------- 1 ----------------
    | RuntimeError: your choice of piston=0.0001, dt=0.01, p_epsilon=-1.66385
    | just caused the volume to become negative, decrease dt in function void
    | velocity_verlet_npt_propagate_AVOVA_And(const ParticleRangeNPT&,
    | const IsotropicNptThermostat&, double, System::System&)
    | (/home/user/espresso/src/core/integrators/velocity_verlet_npt_Andersen.cpp:109)
    +---------------- 2 ----------------
    | RuntimeError: Particle 8 moved more than one local box length in one timestep
    | in function virtual void RegularDecomposition::resort(bool,
    | std::vector<std::variant<RemovedParticle, ModifiedList> >&)
    | (/home/user/espresso/src/core/cell_system/RegularDecomposition.cpp:231)
    +---------------- ... ----------------
    | and 99 more exceptions
    +------------------------------------
```

Here we can see which C++ functions triggered the exception, with line number information. This is incredibly useful to developers. Regular users should save their work and terminate the Python session.

**Exception groups**

Exception groups are handled with this syntax:
```python
try:
    raise ExceptionGroup("there were problems", [OSError("error 1"), SystemError("error 2")])
except* OSError as e:
    print("There were OSErrors")
except* SystemError as e:
    print("There were SystemErrors")
```

or with this syntax (not a good practice):
```python
try:
    raise ExceptionGroup("there were problems", [OSError("error 1"), SystemError("error 2")])
except Exception:
    print("skipping all exceptions")
```

## 2025-06-24

### Shared memory short-range loop

* Verlet list is fully parallel
* force calculation scales reasonably well
* conversion from AoS to SoA currently doesn't scale well, needs to be investigated further

### Lattice-Boltzmann improvements

* zero-centered LB
   * background fluid density is normalized to 1
   * LB population field now stores deviations from the equilibrium population
   * improves numerical accuracy in single-precision kernels
* combined stream-collide kernels
   * single-step streaming and collide
   * 5% speed-up on CPU, 20% speed-up on GPU
   * LB populations now refer to post-collide populations
* MPI+OpenMP LB
   * OpenMP scales better than pure MPI up to 4 threads, beyond that MPI is more favorable
   * some parts of the LB code that are MPI-parallel are OpenMP-serial, needs further work

## 2025-04-29

### Shared-memory parallelism

* MPI: tasks share data by serializing/communicating/deserializing buffers
* SMP: tasks can access each other's data (both read and write)
   * care must be taken to avoid race conditions
   * use abstraction layers (Kokkos, Cabana)
* single-node calculations use OpenMP, multiple-nodes calculation use MPI+OpenMP
* for small parallel jobs, users will most often use OpenMP instead of MPI

## 2025-03-04

### Current progress

* MSD accumulator seems to yields incorrect values after 1 million time steps
* LB GPU implementation doesn't yet support more than 1024 grid point in any direction ([walberla/walberla#255](https://i10git.cs.fau.de/walberla/walberla/-/issues/255))
* EK flux boundary conditions are not stable in the ghost layer
* Heffte re-implementation of the P3M algorithm now works on 1 MPI rank

### NpT-ensemble based on the MTK equations

* current NpT implementation has convergence issues
* current NpT implementation yields incorrect compressibility for a WCA gas
* Nosé–Hoover implementation yields correct compressibility for a WCA gas

### Kokkos-based short-range force calculation

* leverage shared-memory parallelization with Cabana data structures
* store particle cells as a struct of arrays (SoA) instead of the currently implemented array of structs (AoS)
* Cabana leverages Kokkos to run algorithms with various backends, such as OpenMP, CUDA, SYCL, HPX

## 2025-02-11

### Diffoscope

* Diffoscope packager workflow articles on [Fedora Magazine](https://fedoramagazine.org/use-diffoscope-in-packager-workflows/) and [Fedora Project](https://docs.fedoraproject.org/en-US/reproducible-builds/)
   * relevant for open source software that leverages code-generation (Cython, PyStencils)
   * ESPResSo 4.2 now produces reproducible builds on Fedora Rawhide
   * howtos for [Fedora](https://fedoraproject.org/wiki/Changes/ReproduciblePackageBuilds) and [Debian](https://wiki.debian.org/ReproducibleBuilds/Howto)

### Lattice builder

* diamond lattice builder currently being implemented for pyMBE
* offers finer control over network topology, functionalization and coarse-graining workflows