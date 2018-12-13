These are the draft release notes for Espresso 4.0.1
The candidate branch currently is at 
http://github.com/RudolfWeeber/espresso/tree/401test


We are pleased to announce the release of Espresso 4.0.1. 
This release provides a number of corrections for Espresso 4.0.
We recommend that this release be used for all production simulations.
The interface has not been changed between Espresso 4.0 and 4.0.1
However, some bugs were discovered which can affect simulation results.
Below, please find the list of changes. The numbers in brackets refer to 
ticket numbers on http://github.com/espressomd/espresso


Physics related corrections:
  * The GPU lattice Boltzmann method produced incorrect results when
    EXTERNAL_FORCES was not declared in myconfig.hpp (#2241)

  * The temperature fluctuations for the GPU lattice Boltzmann implementation
    were larger than the ones for the Cpu lattice Boltzmann implementation.
    The cause was likely weak or incorrect random number generation.
    The issue was resolved by using library code for a counter-based
    random number generator (Philox) rather than the existing custom code.

  * Particles create by the reaction algorithm were created at rest.
    When combined with MD integration between reaction moves, this might
    lead for a temporary lowering of the temperature. Particles are now
    inserted with a random velocity drawn from the Maxwell-Boltzmann
    distribution (#2377).

  * The torque on self-propelled particles in a lattice-Boltzmann
    fluid was incorrect due to a sign error in the ENGINE feature (#2383)

  * The SimplePore shape was incorrect (#2379)
  
  * The parameters passed to some features were narrowed to single precision.
    I.e., the values used for only accurate up to the 7th-8th significant digit.
    Classes backed by the script interface were affected. This includes
    shapes, LB boundaries, pair criteria and the collision detection (#2379)
  
  * Forces on LB boundaries were incorrect for the CPU LB implementation
    (#2366)

  * In some cases, the Widdom insertion scheme did not fulfil detailed balance (#2294)


Further general corrections and improvements:
  
  * Allow neutral systems in reaction ensemble (#2378)

  * Support re-tuning the dipolar p3m method (#2351, #1937)
  
  * Support checkpointing of the collision detection parameters (#2342)
  
  * Virtual sites tracers: don't complain about missing lb for non-virtual 
    part (#2341)
  
  * Prevent access to non-existent lb nodes from Python
  
  * Opengl wildcard imports + mac fix  (#2295)



Documentation and tutorials corrections and improvements: 

  * Mention how to read h5md files in the docs (#2353)

  * Correct docs for setting the skin (#2340)

  * Corrections to the Lennard-Jones tutorial (#2339)

  * doc: Fixed Gay-Bern formula (#2234)

  * Update PDF of tutorial 6 with bibliography (#2285)


Build system and platform related corrections and improvements:

  * Fix Cython detection on Fedora 29 (#2371)

  * Properly detect CUDA libraries if multiple are available (#2352)

  * Guard tests and compilation for different feature sets
    in myconfig.hpp (#2344, #2326, #2350, #2349, #2335, #2337, #2266)

  * install libH5mdCore (#2277)
  
  * Fix MPI on Ubuntu 18.04 with CUDA (#2271)
  
  * Fix PARTIAL_PERIODIC on big-endian platforms (#2259)

  * Fixes for OpenSUSE rpm build (#2255)

  * ctest: add ARGS option to custom 'make check' (#2252)
  
  * cmake: workaround for cmake bug#18349 (#2244)

  * Remove some superfluous executable bits (#2242)
  
  * Silence arm32 warnings (#2267)
  
  * Fix unit test without SSE instructions (#2265)

Improved testing:

  * Test the LB thermostat (#2391, #2362)
  
  * Better stability of the LB test (#2360)
  
  * testsuite: fix checkpoint test (#2336)
  
  * Test the installation routine (#2268)

  * Improved testing of the cylindrical lb profile observables (#2272)
  
  * testsuite: Check planar shear profile of LB (#2263)

