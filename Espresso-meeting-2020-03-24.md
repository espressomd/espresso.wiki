# New observables framework
- `ParticleTrait`-based observables (Kai+Flo)
- `PidProfileObservable<CoordSystem>` Observables (JN)
- `ProfileObservable<ParticleTrait, CoordSystem>` (JN)
- histogram-based observables are slow (e.g. LB profiles)
- add a method to return `ProfileObservable` axis ranges

# Ongoing Analysis refactor
- distance functions already moved into the `System` class ([#3586](https://github.com/espressomd/espresso/pull/3586))
- convert RDF to a `ProfileObservable` (JN)

# Thermostat correlation issue
- two simulations with seeds 42 resp. 43 will be correlated with time lag 1 ([#3585](https://github.com/espressomd/espresso/issues/3585))
- probably won't make it into 4.1.3, unless it's an easy backport

# CI
* retiring the `clang:6.0` image that used Clang6, cuda 9.0 and Ubuntu16.04 (bee cluster was updated to CUDA 10.2)
   * use the Ubuntu 20.04 image
   * Clang 9 makes several python tests slower: [espressomd/espresso#157 (comment)](https://github.com/espressomd/docker/pull/157#issuecomment-598135878)
   * getting rid of the boost patch (Rudolf)
* 2nd step of increasing min req. boost version (to 1.65 from Ubuntu 18.04, [#3093](https://github.com/espressomd/espresso/issues/3093))
* state of cuda images
   * cuda libraries don't match with the cuda docker base images, `cuda:latest` is the only version that might still work
   * use the Ubuntu packages `libcudart10.1` and friends in the Ubuntu 20.04 image instead of relying on Nvidia docker images?

# Cell system/Coldet
* refactor the cell system (Flo, [#3589](https://github.com/espressomd/espresso/pull/3589))
   * simplify the Cell system interface
   * remove state tracking

# Other
* LB interpolation wrong near a boundary interface (Rudolf)