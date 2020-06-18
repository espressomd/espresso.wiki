# ScaFaCoS MMM2D issue
* MMM2D issue was reported on the ScaFaCoS project ([scafacos/scafacos#28](https://github.com/scafacos/scafacos/issues/28))
* not directly comparable to ESPResSo ELC
* MMM2D last maintained version is in ESPResSo 4.1
   * can be used as reference
   * no longer maintained

# Stokesian status update
* CMake logic is ready
* GPU code compiles on NVCC, Clang, HIP
* GPU tests fail CI (JN+Carl)
* after tests are passing CI, Henri can move the project to a repository
* lubrication correction will be implemented later

# Summer school
* CECAM cancelled all events until September
* fully virtualizing the school:
   * server-based IPython notebooks (Carl)
   * participants need to work in small groups (BigBlueButton has breakout rooms, get professional advice)
   * Stuttgart students will be physically present (at the moment, only 10 people are allowed in the CIP pool)
   * pre-record the talks during the summer, including for external speakers (and scientific talks?)
   * we'll need twice more people for the tutorials
   * time zone issues?
   * update the CECAM page accordingly, explaining it'll be interactive, videos will be made publicly available (JN)
* Christian won't be available during the school
* 2021 call closes July 19 (JN)

# NpT integrator
* not well tested
* code difficult to maintain
* pressure calculation should re-use the pressure observable

# WaLBerla
* now running with more than 2 MPI ranks
* engine code needs to be checked again (Christoph)
* LB pressure (Ingo)
* LB thermalization (Michael)
* VTK output (JN) and checkpointing