# Fixing the random P3M tuning failures in CI

* Drude sample test fails CI ([#3104](https://github.com/espressomd/espresso/issues/3104)), probably caused by an incorrect tuning of the `r_cut` parameter
   * prevent `r_cut` values inferior to LJ `sigma` with a user-supplied `r_cut_min` in the tuning function (@fweik, [#3437](https://github.com/espressomd/espresso/issues/3437))
* P3M benchmark fails CI ([#2924](https://github.com/espressomd/espresso/issues/2924)), the test was removed, cause is unclear

# Planning tasks discussed in the summer school dev meeting

* do core team weekly meetings on Monday at 1 pm
* comment on dependencies between PRs, especially on docker (+request multiple reviews)
* communicate the issues that prevent the merging of a PR (e.g. misuse of the interface)
* experiment with releasing task schedules (@jngrad, @RudolfWeeber)

# New numpy release cycle

* [NEP 29 - Recommend Python and Numpy version support as a community policy standard](https://numpy.org/neps/nep-0029-deprecation_policy.html)
* [support table](https://numpy.org/neps/nep-0029-deprecation_policy.html#support-table) and [drop schedule](https://numpy.org/neps/nep-0029-deprecation_policy.html#drop-schedule)
* need to sync espresso dependencies with the ones in Ubuntu 20.04 and correctly pin the ones installed via pip in order to avoid incompatibility issues (like [#3420](https://github.com/espressomd/espresso/issues/3420))
* espresso should only support the last LTS + 1 year (3 year time-window)
* try Ubuntu 20.04 in CI at the beginning of April

# Support for i586 architecture

* tested in CI by Christoph Junghans
* add `-no-sse` to the compiler flags on 32bit to simulate i586?
* or drop i586 support since 32bit is no longer supported on Ubuntu 20.04

# Coding day

* semester ends on Feb 7, doodle for Feb 10-14