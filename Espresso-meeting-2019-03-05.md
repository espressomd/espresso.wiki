# Coding day wrap-up
* back-communication of ghost forces: still need to do thermalized bonds and DPD
* angle forces: re-derive formula
* polymer placement code: in progress
* soft-sphere: done
* LB checkpoint: [#2555](https://github.com/espressomd/espresso/issues/2555)
* waLBerla integration: in progress, [todo list](../walblera_integration_todods)
* containers migration to Python3: not done yet

# Espresso plans

* Espresso 4.0.2 bugfix release:
   * time-step change causes velocity change
   * wrong sign in tabulated potentials
   * [milestone](https://github.com/espressomd/espresso/milestone/6?closed=1)
* mailing list: communicate on platforms removed from testing
* consider binary releases (Flatpak)
* consider moving the developer's guide from Sphinx to the GitHub wiki ([Development](../Development))

# Doxygen coverage

coverxygen:
* https://github.com/psycofdj/coverxygen
* extended version available at /work/jgrad/coverxygen
   * the plain text summary now reports:
      * tallies for function parameters and template parameters
      * coverage diff between two commits
   * the website now reports:
     * a new column for undocumented functions (as a subset of the undocumented lines column)
     * lists of undocumented functions in dedicated pages
     * a detailed explanation of what is missing (when hovering the mouse over a red line, a tooltip appears):
        * missing `@file` block
        * missing Doxygen block for variables and enum/union/struct/class members
        * for functions, provides a list of missing `@param` and `@tparam` blocks
     * undocumented enum values are no longer undocumenting the entire enum

# What's new with C++14
* https://github.com/AnthonyCalandra/modern-cpp-features/blob/master/CPP14.md
   * Generic lambda expressions
   * Lambda capture initializers
   * Return type deduction
