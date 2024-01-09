# Proceedings of the 2024 ESPResSo meetings

## 2024-01-09

### New live visualizer

* ZnDraw bridge is currently being developed for ESPResSo
* supports live visualization in the web browser
* the plan is to re-implement all features available in the ESPResSo OpenGL visualizer

### Dropping CUDA 11 support

* CUDA 12 will be the default in Ubuntu 24.04, due April 2024
* CUDA 12 is required for C++20, which makes contributing to ESPResSo significantly easier ([#4846](https://github.com/espressomd/espresso/issues/4846))
* compute clusters and supercomputers where ESPResSo is currently used already provide compiler toolchains compatible with CUDA 12