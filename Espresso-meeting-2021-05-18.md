# Packaging
* Ubuntu, Debian ([#4185](https://github.com/espressomd/espresso/pull/4185))
* with a PPA, one can download the .deb file directly from the browser
* depending on the maintenance costs, we could later consider providing ESPResSo in one of the Ubuntu repositories instead of a PPA
* create a stable build and a nighly build (e.g. for summer schools)

# waLBerla progress
## Integration
* ESPResSo does the collision first and the streaming second, waLBerla does it the other way around, this has led to instabilities until recently
* waLBerla can use the collide-push schema, but with degraded performance
* still missing in our walberla branch: stress tensor and electrokinetics

## Pystencils EK
* integrate the ekin kernels in our walberla branch
* coordinate between Ingo, Michael, Alex, Rudolf

## LB boundaries per node
* [#4252](https://github.com/espressomd/espresso/issues/4252)

# Reaction algorithms
* [#4251](https://github.com/espressomd/espresso/issues/4251#issuecomment-842142867)
* discuss plans for the Reaction code with the Peter group
* look into improving runtime of the constant pH tutorial
* the Wang-Landau algorithm is not used at the ICP

# Coding Day
* ~10 ICP participants and ~5 external contributors
* consider pair programming for PR reviews or knowledge transfer with C++/python/git

# Works in progress
* Error analysis tutorial ([#4174](https://github.com/espressomd/espresso/pull/4174)) (@jngrad for the review, @Carl)
* Bond refactoring ([#4225](https://github.com/espressomd/espresso/issues/4225)) (@jngrad for the PR draft, @Carl to finalize it)
* Gibbs Ensemble ([#4243](https://github.com/espressomd/espresso/pull/4243)) (@Rudolf for the review)