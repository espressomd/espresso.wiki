# Bugfix release

* ELC bugfix in #3731 needs to be backported to 4.1.3rc (@reinaual)

# GPU support

* mailing list survey: GPU is only used for LB and direct summation
   * LB: can be OpenMP-parallelized in walberla
   * direct summation: could be MPI-parallelized
* 4.2.0 release: keep GPU support
* 4.3.0 release: will use walberla, at which point GPU support can be re-assessed

# CMake optional features

* optional packages can be silently skipped if dependencies are not found when passing CMake flag `-DWITH_OPTIONAL_FEATURE=ON`
* opt-in vs. opt-out vs. implementing (and maintaining) an ON/OFF/IF_AVAILABLE option macro in CMake
* check for a mechanism in CMake to detect if the value of an `option()` was default-set or user-set (@jngrad)

# User survey

* mailing list is not optimal for surveys: too few people are subscribed, and not everyone might be reading it
* reach out to users based on recent publications citing es (@jngrad + HiWi) and to former participants of the espresso school
* get more people on the mailing list, e.g. by inviting people to subscribe with a message on the espresso download page and on the GitHub page (@jngrad)
* get feedback from people who do not use espresso anymore

# Summer school

* postpone details to the next meeting