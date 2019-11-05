# Collision detection and bond breaking

* sticking to surface of shapes, probability or breaking based on energy, force or distance, but not history
* bond creation between particles of specific types, in the future could use virtual sites as reactive sites
* currently bond creation and breaking is done via python every few time steps
* could use exception mechanism to pause the integration loop and handle bond status in python (using a runtime error queue)
* active site becomes inactive after collision, change type upon collision
* keep three-particle collision (creates angle bonds)
* make sure bond creation does not happen at the same time as bond breaking to avoid reforming the same bond
* particle types cannot change during the integration loop
* find a volunteer to implement it, Rudolf can help but not full time

# bors tooling

* bors often pushes twice to the staging branch, auto-canceling the right pipeline half the time
* risk of timeout of not manually checked
* randomly pushes to the python branch, triggering a useless CI pipeline
* report issue

# Ekin and waLBerla

* lbmpy: will be open source once the paper is out, in the meantime can ship ES with generated code
* still thermalization issues, should be fixed soon
* disagreement between ES and waLBerla for MPI node assignment when 4+ threads are used
