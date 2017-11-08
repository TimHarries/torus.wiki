%META:TOPICINFO{author="DavidAcreman" date="1225364079" format="1.1"
reprev="1.5" version="1.5"}%
%META:TOPICPARENT{name="TorusStableVersions"}%

## Torus Stable version 1.1

Torus v1.1 was tagged on 30 October 2008. This page was used to list
developments which were included in this version.

### Planned developments

#### Dave A.

Improve generation of output files by SPH-Torus so that important files
are not overwritten if a run has to restart. The intention is to use the
new vtk file format and to have some way to relate the Torus output
files with the corresponding SPH output files.

Add a disc benchmark which checks SPH-Torus. This benchmark has shown up
a number of issues with the way in which the Torus grid is generated
from SPH particles resulting in some changes to amr\_mod.

### Implemented developments in v1.1

The following major changes were made between v1.0 and v1.1:

  -  All calls to PGPLOT removed from source and references to pgplot
    libraries in the Makefile removed
  -  Output of ascii VTK format files implemented. Allows viewing of
    grid data using VISIT
  -  Flexibility added to output grid files in order to ensure backwards
    compatibility (see gridio\_mod.f90)
  -  Various improvements to phaseloop and lucy algorithm convergence
  -  Code now agrees with new RT benchmark designed by Christophe Pinte
    and Tim Harries
  -  Optimizations by David Rundle to speed up lucy algorithm

### Tests

The stable version tests ran the 2D disc and molebench benchmarks for
the intelmac and ompi systems, both with and without debug flags (8 runs
in total). The 3D cylindrical polar disc benchmark was run for the ompi
system only, both with and without debug flags (2 additional runs). All
compilations completed without compiler warnings for the same set of
compiler flags used for v1.0.

\-- Main.TimHarries - 24 Oct 2008
