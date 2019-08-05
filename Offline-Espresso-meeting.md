# The meeting

There is an offline Espresso meeting held at the ICP every 3 weeks. There issues that
came up in the development are discussed as well as plans and experiences are exchanged.
Everybody who wants to attend in person or via video conferencing is welcome to do so.
Please contact one of the maintainers for further information.
If you want to discuss an issue feel free to add it to the List in the next section.

## Date

The scheduled date for the next meeting is August 6th.

## Agenda for next meeting

- explain recent major changes to the codebase
   - "newstyle" classes in Python3 and simplified inheritance syntax ([#3026](https://github.com/espressomd/espresso/pull/3026))
   - tutorials now in continuous delivery ([#3024](https://github.com/espressomd/espresso/pull/3024))
   - Vector3d-based operations on vectors, force/energy kernels refactor (target: 4.1, [#3032](https://github.com/espressomd/espresso/pull/3032), [#3039](https://github.com/espressomd/espresso/pull/3039))
   - planned refactoring of bonded IA structures and force/energy kernel signatures (target: 4.1 or 5, [project Interaction Kernel Refactoring](https://github.com/espressomd/espresso/projects/6))
- handle long-standing PRs
   - MMM2D and ELC ([#2725](https://github.com/espressomd/espresso/pull/2725))
      - consider closing the PR and only keep the cherry-picked improvements in mmm2d.cpp ([python...reinaual:singleCharge2D](https://github.com/espressomd/espresso/compare/python...reinaual:singleCharge2D#diff-74287e0a2c4962018f15a9145a4464a4), maybe conflicts with [#3022](https://github.com/espressomd/espresso/pull/3022))
      - evaluate the maintenance effort of the ELC feature in light of the numerous issues ([#2685](https://github.com/espressomd/espresso/issues/2685), [#3001](https://github.com/espressomd/espresso/issues/3001), [#3003](https://github.com/espressomd/espresso/pull/3003))
      - I think MMM2d is typically only used as a reference method and not for production, where one would
        use ELC. I think it's therefore an unreasonable burden to have it around in it's current form. 
        In it's current form it is the only method that requires direct access to the cells (because it
        uses those as layers), it is the only method that has an anisotropic cutoff and this only method
        that needs the layerd cell system. Especially the direct cell access is problematic, as this blocks
        separating the interaction calculation from the cell system implentation; I can't see how we can
        maintain this in the future. The dielectric support also has very poor code quality (it was
        apparently added after the original implementation). MMM2d can also be run as a pure pair interaction
        using the nsquare cell system. This of course has worse performance, but it makes most of the code
        go away. I think this is good enough for a reference method. (fw)
        
   - Lees-Edwards/LBCPU incompatibility for 4.1
      - Since I won't be at the meeting here is my opinion: 
         I think the actual point here is to find a proper solution for
         the LB particle coupling. The problems stem from the fact that
         for LE the ghost shifts have been removed. The fact that this
         broke the LB coupling should already be a clear pointer that the
         current particle coupling scheme is not a good design, clearly the
         LB coupling an the internals of the DD should be independent. 
         Currently the LB couples also to ghost particles, which don't get forces
         from the coupling but contribute to the force density field of the LB. In
         doing this, it makes implicit assumptions about the ghost particles, which
         are an implementation detail of the cell system, including assumptions about
         the ghost shifts; these implicit assumptions are broken by removing the ghost
         shifts, which breaks the coupling. 
         Removing the CPU LB won't solve anything, because the exact same issue
         will arise with walberla.

         The proper solution for this would be to only couple to the local particles
         of each node, and the reduce the halo regions of the LB force density across
         nodes. With this the LB coupling only needs the bounding box for the local particles
         as input. It can then choose a halo which extends its local grid volume so that it
         covers this bounding box, and otherwise work independent of the cell system. Code for
         this already exists in Espresso, because this is exactly how the charge density for
         P3M is collected. This code could be reused. This is clearly the better solution.
         I think this needs to be properly addressed before the ghost shifts can be removed. 
         More generally speaking, the current implementation tries to be _clever_ and avoid one
         communication by introducing additional coupling between otherwise independent components
         of the code, which hampers the extensibility of the code. We can now either learn from
         this and rectify this mistake, or replicate the problem. (fw)
   - Brownian Dynamics
     - I'm strongly against adding anything to the integration/propagation before it has
       been refactored to state that one can reason about it. (fw)
   - ENGINE on CPU LB



# Proceedings of the Espresso meeting
- [2019-06-25](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-06-25)
- [2019-05-07](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-05-07)
- [2019-04-29](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-04-29)
- [2019-04-16](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-04-16)
- [2019-03-26](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-03-26)
- [2019-03-05](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-03-05)
- [2019-02-12](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-02-12)
- [2019-01-22](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2019-01-22)
- [2018-09-11](https://github.com/espressomd/espresso/wiki/Espresso-meeting-2018-09-11)
