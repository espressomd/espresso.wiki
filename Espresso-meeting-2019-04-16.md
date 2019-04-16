# Branch protection and bors tooling
* bors bot:
   * merge queue: combine multiple PRs
   * checks the merge on the `staging` branch before merging on `python`
   * bors always gets the PR up-to-date before merging
   * maintainer: trigger the merge by posting the comment `bors r+`
* branch protection: can't merge until CI passes
* PR must be approved by 1 person
* consider applying formatting automatically during the merge

# LB/Ekin/Walberla strategy/time line
* GPU LB boundaries: fixing the code is time consuming
* keep GPU LB in 4.1 release
* WaLBerla: thermalization is still missing
* Lees-Edwards progress

# ELC dielectric contrast state and bad test coverage
* Konrad is looking into it
   * [#2685](https://github.com/espressomd/espresso/issues/2685), [#2723](https://github.com/espressomd/espresso/issues/2723)





