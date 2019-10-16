# 4.1.1 bugfix release

* [release checklist](https://github.com/espressomd/espresso/wiki/es-411-release-notes), [milestone](https://github.com/espressomd/espresso/milestone/7)
* thermostats and integrators checkpointing silently broke in 4.1.0 ([#3245](https://github.com/espressomd/espresso/pull/3245))
* constant pH tutorial: create a PR without unit conversion from [#3184](https://github.com/espressomd/espresso/pull/3184) for 4.1.1 and work on a unit conversion with pint for 4.2.0: Jonas
* removal of the old RE tutorial ([#3211](https://github.com/espressomd/espresso/issues/3211))
* fix NpT interface ([#3253](https://github.com/espressomd/espresso/pull/3253))
* fix broken build system ([#3228](https://github.com/espressomd/espresso/pull/3228))

# State of large PRs

* Matheval ([#1644](https://github.com/espressomd/espresso/pull/1644)): a few use cases for which it can be better than tabulated interaction, could be used in virtual sites, will increase the maintenance effort of espresso if included, should be included as a library via a git subtree or submodule: Rudolf + maybe JN
* Stokesian dynamics ([#3241](https://github.com/espressomd/espresso/pull/3241)): Michael + a HiWi (maybe Alex, Jan or a new one)
* Brownian dynamics ([#1842](https://github.com/espressomd/espresso/pull/1842)): requires a quick refactor of Velocity Verlet
* waLBerla, Lees-Edwards ([#2976](https://github.com/espressomd/espresso/pull/2976)): issue with thermalization

# Code quality and linting

* new autopep8 version introduced in 4.1
* automatic sorting of import statements
* pylint ([#3194](https://github.com/espressomd/espresso/issues/3194))
   - prevent the introduction of dangerous code (wildcard imports, function overloading, mutable optional value arguments)
   - don't include rules for trivial style changes in CI
   - developers should comment on the PR which rules should be included in CI
* shellcheck ([#3242](https://github.com/espressomd/espresso/issues/3242))
   - look for replacing bash scripts by Python scripts
