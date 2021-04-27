# LBs: similarities and differences

* test with the time evolution of a LB cell force impulse
   * LB GPU, lbmpy agree
   * different result for LB CPU
   * ESPResSo+waLBerla streams forces one time step later, could explain the particle coupling instability in the thermalized case
   * run the test again (@Kai)
* ESPResSo only uses shear relaxation, other relaxations constants are zero

# Summer school

* Lectures/talks asked from external speakers
   * contact the speakers to confirm attendance (@Rudolf)

* What tutorials do we offer (and hence have to have in good shape)
   * LB tutorial needs to be split (ICP, @Alex S)
   * active matter tutorial needs to be converted to a Jupyter notebook (ICP, @Christoph)
   * constant pH tutorial requires extra features (@Peter, @David)
   * blood cell tutorial needs to be developed externally
   * blood cell feature isn't fully integrated in ESPResSo 4.2

# Moving the documentation to GitHub pages

* new website: https://espressomd.github.io/
* helps shield our webserver from side-effects of the CI/CD infrastructure

# Next coding day

* doodle