# Coding Day wrap-up

- pair programming: mixed feelings but overall went reasonably well, helpful when one member of the team has less experience, VS code is useful once people are familiar with the Teams interface
- in 4.2-dev, ekin is tightly coupled to the LB GPU code, which prevents refactoring the ekin setters; the plan is to make the setters private to prevent users from accidentally modifying the ekin properties after ekin was initialized (@Christoph)
- waLBerla changes have side effects that need to be resolved (@Ingo, @Michael)
- the global variables communication code was completely rewritten
- LB tutorial split:
   - short Langevin tutorial
   - shorter LB tutorial (LB theory, Poiseuille flow)
   - polymer+langevin tutorial (check ACF integration limits with the criterion explained in the error analysis tutorial part 2, change Rg, Rf, etc. plots to log-log scale)
   - @David
- constant pH tutorial: work in progress
- constant pH refactoring: merged
- Wang-Landau: the class is tightly coupled to the other reaction methods, which slows down development of the other classes

# Core team Kanban board

- keeps track of big projects with high priority

# Summer school 2022

- CECAM deadline: 18 July 2021
- possible topics: waLBerla, Shan-Chen, reaction-advection, ekin, multiphase/multiscale
- invite someone from the datascience community, like pandas?

# EKin in Walberla
- [#4267](https://github.com/espressomd/espresso/issues/4267)