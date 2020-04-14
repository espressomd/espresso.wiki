# CUDA 10.1 compatibility issues with Ubuntu 20.04 build environment
* GCC 9.3 and Clang 9.0 (#3654)
   * in the Ubuntu 20.04 dockerfile, use the older compilers
* boost 1.71 (#3650)
   * try older clang version (JN)
   * ship boost with espresso?
   * replace boost::mpi by HPX and other boost features by standard features?
* thrust 1.9.3 (#3636):
   * either provide the patch (seems to already be in OSX)
   * or ship thrust 1.9.5 with espresso (look for compatibility table with cuda versions)

# Stokesian Dynamics management by the core team
* a few remaining tasks: documentation, RNG issue
* document integration scheme
* decide who reviews the PR

# Observable refactor status
* short term:
    * review observable edges (#3608, Rudolf)
    * refactor profile observables, if need be add unit tests (JN)
    * implement RDF as an observable (JN)
* long term:
    * implement ParticleTraits (Kai)
    * use boost histograms instead of the custom code? requires boost 1.70

# Status of waLBerla integration
* shared pointers still cause double free (#2701)
   * Michael can have a look
* seek to establish direct contact with the waLBerla team