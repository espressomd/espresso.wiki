# Integrating waLBerla LB
- remove espresso LBCPU in the PR integrating waLBerla LBCPU
- waLBerla doesn't currently have LBGPU implementation that can be integrated in espresso out-of-the-box
- EKCPU can be implemented using stencils
- EKGPU in waLBerla is unclear
- Lees-Edwards depends on LBCPU only
- find out which LB systems are sensitive to single-precision on GPU
- quantify speed-up of espresso LBGPU vs waLBerla LBCPU

# January coding day
- factor out globals
- refactor the analysis functions
- CIP pool only available on Fridays

# Planned projects
- Particle collision: have a technical meeting on particle creation (Flo, Rudolf, Ingo, Christoph, Philip)
- MMM2D: check for feature in Scafacos
- ELC: schedule meeting
- GitHub Actions: could replace GitLab-CI when more features become available, defer for a few months