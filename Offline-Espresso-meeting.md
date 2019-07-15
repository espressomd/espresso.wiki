# The meeting

There is an offline Espresso meeting held at the ICP every 3 weeks. There issues that
came up in the development are discussed as well as plans and experiences are exchanged.
Everybody who wants to attend in person or via video conferencing is welcome to do so.
Please contact one of the maintainers for further information.
If you want to discuss an issue feel free to add it to the List in the next section.

## Date

The scheduled date for the next meeting is July 16th.

## Agenda for next meeting

- How to handle Lees Edwards/LBCPU incompatibility for 4.1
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

- Remaining tasks for 4.1

- Responsibilities for lectures/tutorials at Espresso Summer School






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
