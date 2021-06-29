# ESPResSo summer school 2021
## Decision on format

* hybrid: offline for people who can safely travel to Germany, online for the other
   * max 10 people in CIP pool and seminar room, depending on rules that will be released in September
   * lectures: live if the speakers are present, otherwise possibility to record in advance

## State of tutorials

* error analysis: still waiting for a review on part 2
* LB tutorial: waiting for a review
* reaction tutorial: still a WIP
* active matter: for next coding day

# Coding day

* do a poll (@Rudolf Weeber)

# MPI vs. shared memory parallelization

* the custom MPI framework in ESPResSo makes maintenance of the script interface complex, especially regarding checkpointing
* OpenMP benefits from shared memory on NUMA architectures; simulations would be limited to up to 32 dual-threaded cores depending on hardware
* from a maintenance point of view, this change would be irreversible
* consult the community on the mailing list

# Future of checkpointing

* object containers (e.g. LB boundaries, shape-based constraints, in the future bonded interactions) are not restored on all MPI nodes when reloading a simulation from a checkpoint file (#4280)
* possibility: only store the system state (particles, interactions, random seeds, box_l, LB, observables in accumulators, total simulation time), then let the user re-run the script with this state as initial conditions
* for now, disable checkpointing for object containers (#4287)

# Future syntax for particle access, removal/replacement of []-operator from system.part

* `system.part[:10]` returns a range of all particles whose `id` is less than 10, instead of returning the first 10 particles
* this can lead to unexpected results when particles ids are not consecutive and starting from zero
* proposal: use `system.part.by_id(10)` and disable the `[]-operator`