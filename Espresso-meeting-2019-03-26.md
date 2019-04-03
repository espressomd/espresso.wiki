# LB code
- LB boundary force
   - results very sensitive to input parameters [#2624](https://github.com/espressomd/espresso/issues/2624)
   - disable that feature in 4.0.2
   - check LB tutorial
- LB stress [#2054](https://github.com/espressomd/espresso/pull/2054)
- 3pt coupling disabled for now

# Features documentation
- document the implementation of commonly used features directly in Doxygen:
   - observables
   - shapes
   - interactions
   - parallel algorithms accessing particles
- document in Sphinx where to find these classes in the core

# CI robustness, monitoring
- multiple sources of failures:
   - frequent timeouts
   - random errors (failed code coverage files upload, etc.)
   - can be hardware-dependent
   - down runners
   - hard to reproduce some issues
- form a group to improve CI reliability (Frank, Jean-Noël, Rudolf, Kai)

# Introduction of a staging branch
- master branch is often failing CI after a merge
- master has more thorough tests
- plans:
   - notify when master fails
   - use a staging branch to merge PRs, then merge into master if thorough CI passes
   - Jean-Noël should look into it
      - configure GitHub accordingly
      - branch protection on master
      - look into GitLab Enterprise to mirror the GitHub repository

# Open and recently merged pull requests
- 4.0.2rc [#2585](https://github.com/espressomd/espresso/issues/2585)
- MPI PR waiting for review [#2593](https://github.com/espressomd/espresso/issues/2593)
- GPU LB checkpoint now works [#2511](https://github.com/espressomd/espresso/issues/2511)
- philox RNG on thermalized bonds, dpd, etc.
- struct Particle refactor [#2296](https://github.com/espressomd/espresso/issues/2296): wait for ghost and communication refactors ([#2400](https://github.com/espressomd/espresso/issues/2400), [#2394](https://github.com/espressomd/espresso/issues/2394), [#2478](https://github.com/espressomd/espresso/issues/2478))
- Coulomb and dipole refactoring waiting for feedback [#2512](https://github.com/espressomd/espresso/issues/2512)
- LB stress

# Espresso 4.1 roadmap
- waLBerla progress
- thermalization
- don't release before summer school

# Tutorials
- consider reproducing literature results
   - electrostatics tutorial: currently, only salt crystal
   - find relevant literature results to implement: Rudolf + Christian
- review and merge tutorials CI [#2452](https://github.com/espressomd/espresso/pull/2452)

# Next coding day
- next week (see Doodle)
