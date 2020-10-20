# Fixing tutorial issues discovered during the school
* address currently opened tickets (schlaicha, jngrad, pkreissl)
* consider creating a tutorial for error analysis (Carl)
* implement autocorrelation method in the Correlator framework
* rename all tutorials, use abbreviations in CMake commands

# Discuss aim/purpose of tutorials
* ELC+ICC tutorial to replace the crystallization tutorial (areinauer)
* split tutorial 04 into two LB and polymer tutorials (christophlohrmann)
* tutorial 12: long runtime with electrostatics enabled, look for an analytical form for the curve

# Removal of AMD GPU and Intel compiler support
* ROCm packages are not stable enough and CI requires frequent troubleshooting
* the Intel docker image has to be built manually, move MPICH to the Fedora image