# Radiation Hydrodynamics

Radiation hydrodynamics models combine the domain decomposed photoionization and hydrodynamics routines in Torus to perform simulations where the evolution of the radiation field and material dynamics are not independent. 

The algorithm that Torus uses performs an initial radiative transfer calculation to give the starting state of the grid. It then performs sequential hydrodynamics and radiative transfer steps.

To run a radiation hydrodynamics model, the following needs to be included in your parameters file:
```
radiationhydro T
hydrodynamics T
splitovermpi T
photoionphysics T
```

Radiation hydrodynamics models are domain decomposed and thus require the same number of processors as specified in [Running photoionization models](PhotoionizationModels). It is also possible to scale up the number of processors used by running a hybrid MPI/OpenMP model. This requires one node for each of the processors that would normally be required. For example, a 3D job using 9 processors will now require 9 nodes and a 3D model using 65 processors will now require 65 nodes(!). In hybrid mode, the initial processors use one MPI process on the node and the rest contribute to the OpenMP part of the calculation. To run in hybrid mode just compile with `openmp=yes`, you will also need to modify your jobfile - contact your system administrator for help with this.