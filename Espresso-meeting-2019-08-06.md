# Recent major changes to the codebase

- "newstyle" classes in Python3 and simplified inheritance syntax ([#3026](https://github.com/espressomd/espresso/pull/3026)):
```python
class A(object):
    def __init__(self):
        pass

class B(object):
    def __init__(self):
        super(B, self).__init__()
```
  becomes
```python
class A:
    def __init__(self):
        pass

class B:
    def __init__(self):
        super().__init__()
```

- tutorials now in continuous delivery ([#3024](https://github.com/espressomd/espresso/pull/3024))
   - writing tests: [wiki:Testing/tutorials](https://github.com/espressomd/espresso/wiki/Testing#tutorials-samples-benchmarks), ex: [04-LB-part-4](https://github.com/espressomd/espresso/blob/python/testsuite/scripts/tutorials/test_04-lattice_boltzmann_part4.py)
   - deploy tutorial: [wiki:Documentation/tutorials](https://github.com/espressomd/espresso/wiki/Documentation#tutorials), ex: [04-LB-part-4](https://github.com/espressomd/espresso/blob/python/doc/tutorials/04-lattice_boltzmann/CMakeLists.txt)
    - tests (in Python) and deployment (in CMake) share the same syntax
- Vector3d-based operations on vectors, force/energy kernels refactor (target: 4.1, [#3032](https://github.com/espressomd/espresso/pull/3032), [#3039](https://github.com/espressomd/espresso/pull/3039))
   - espresso developers shouldn't manually write vector cross products, dot products, hadamard products or scalar products anymore
   - parts of the code already converted to the Vector3d syntax: shapes, constraints, force functions, energy functions, electrostatics, magnetostatics
   - if any merge conflict occurs in PRs, @jngrad can help
- planned refactoring of bonded IA structures and force/energy kernel signatures (target: 4.1 if possible)
   - see project [Interaction Kernel Refactoring](https://github.com/espressomd/espresso/projects/6)

# HIP review

- list of HIP-related issues created after the last meeting: [#2973](https://github.com/espressomd/espresso/issues/2973)
   - list of PRs where HIP was involved:
     [#3005](https://github.com/espressomd/espresso/pull/3005),
     [#2984](https://github.com/espressomd/espresso/pull/2984),
     [#2982](https://github.com/espressomd/espresso/pull/2982),
     [#2937](https://github.com/espressomd/espresso/pull/2937),
     [#2933](https://github.com/espressomd/espresso/pull/2933), 
     [#2878](https://github.com/espressomd/espresso/pull/2878)
   - helped with floating-point precision and incorrect loop unrolling in CUDA code
   - keep HIP support as experimental feature


# New coding day

- last one cleared a lot of tickets
- Rudolf will organize the next one

# Handle long-standing PRs

- MMM2D and ELC ([#2725](https://github.com/espressomd/espresso/pull/2725))
   - consider closing the PR and only keep the cherry-picked improvements in mmm2d.cpp ([python...reinaual:singleCharge2D](https://github.com/espressomd/espresso/compare/python...reinaual:singleCharge2D#diff-74287e0a2c4962018f15a9145a4464a4), maybe conflicts with [#3022](https://github.com/espressomd/espresso/pull/3022))
   - ELC still requires a lot of maintenance ([#2685](https://github.com/espressomd/espresso/issues/2685), [#3001](https://github.com/espressomd/espresso/issues/3001), [#3003](https://github.com/espressomd/espresso/pull/3003))
   - prepare meeting with Alex, Kai, Rudolf, JN
   - MMM2D is slow and only used for reference, ELC is used for production. MMM2D currently requires direct access to the cells (because it uses those as layers), it is the only method that has an anisotropic cutoff and this only method  that needs the layered cell system. The direct cell access blocks separating the interaction calculation from the cell system implementation; this is not maintainable on the long term. Since MMM2D can also be run as a pure pair interaction using the nsquare cell system (at the cost of worse performance) it can still be used as a reference method, without that direct access to the layered cell system.
   - The MMM2D dielectric support also has very poor code quality (it was apparently added after the original implementation).
        
- Lees-Edwards/LB CPU incompatibility for 4.1 [#2976](https://github.com/espressomd/espresso/pull/2976)
   - Issue with particle coupling scheme. For LE the ghost shifts have been removed. But LB couples also to ghost particles, which don't get forces from the coupling but contribute to the force density field of the LB. In doing this, it makes implicit assumptions about the ghost particles, which are an implementation detail of the cell system, including assumptions about the ghost shifts; these implicit assumptions are broken by removing the ghost shifts, which breaks the coupling. The same issue will probably be present in walberla.
   - Possible solutions:
     - fweik: only couple to the local particles
       of each node, and the reduce the halo regions of the LB force density across
       nodes. With this the LB coupling only needs the bounding box for the local particles
       as input. It can then choose a halo which extends its local grid volume so that it
       covers this bounding box, and otherwise work independent of the cell system. Code for
       this already exists in Espresso, because this is exactly how the charge density for
       P3M is collected. This code could be reused.
       I think this needs to be properly addressed before the ghost shifts can be removed. 
       More generally speaking, the current implementation tries to be _clever_ and avoid one
       communication by introducing additional coupling between otherwise independent components
       of the code, which hampers the extensibility of the code.
     - Rudolf: remove LB CPU after 4.1, then add walberla and LE, then fix the particle coupling
   - walberla has thermalization mostly fixed

- Brownian Dynamics [#1842](https://github.com/espressomd/espresso/pull/1842)
     - delay this PR
     - fweik: don't add anything to the integration/propagation before it has
       been refactored to state that one can reason about it.

- ENGINE on CPU LB
   - test relies on hardcoded data, which is different for LB GPU/CPU
   - forces need extra tests

# Reminder for summer school responsibilities
- check tutorial correctness 3 weeks before the school starts
