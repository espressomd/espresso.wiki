# 4.1.3 release

Sources of bugs in 4.1.2:
* several python tests either did not run or the assertions statements were malformed
* bugs in the script interface were not detected due to insufficient coverage, it's now 94% covered
* OpenGL-related bugs cannot be detected in CI

Physics-related bugs are limited to LB boundaries, agrid calculation and shape distance calculations.

# Planned 4.2.0 release

New features:
* Brownian and Stokesian Dynamics
* MD load balancing
* probably Lees Edwards

Core changes:
* ghost communication simplification
* topology refactor: introduces overhead in NpT simulations

# Summer school program and organization

* we need shorter lectures and record them in advance, with good quality so we can re-use them
* there should be a Q&A session after lectures to keep the school interactive
* sort out this week the details of the lectures
* we can get technical support from a HiWi for the videoconferencing
* VS Code for a shared programming environment, could be used in 5-people teams, think of a different way of running the tutorials
* limit capacity to 20 participants (4 teams of 5 people)