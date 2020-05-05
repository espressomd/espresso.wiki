# Stokesian Dynamics integration

* making SD an external library via e.g. a submodule
* focus core team efforts on the interface with the library
* lubrication still needs fixing, can be deferred for now

# LB benchmarking and the future of CUDA in Espresso

* cost of GPU infrastructure maintenance in continuous integration is high
* GPU LB only brings a 2x to 3x speed-up over CPU LB
   * particle communication between CPU and GPU is the limiting factor
   * double precision has bad performance on most GPU hardware
   * single vs. double precision issues are visible e.g. in electrophoresis of a sphere, or with mass drift in long LB simulations
* communicate these issues with the community and get an idea of how many people are actually using GPU acceleration (@RudolfWeeber)

# Contribution guidelines and early decision making on contributions

* update CONTRIBUTING.md (@RudolfWeeber)

# Espresso summer school

* do the school physically if international travel is allowed in October, otherwise virtualize the school
   * make decision in June
   * accept enrollments for now (@jngrad)

