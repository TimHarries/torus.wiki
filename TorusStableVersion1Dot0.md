%META:TOPICINFO{author="DavidAcreman" date="1214996072" format="1.1"
reprev="1.1" version="1.1"}%
%META:TOPICPARENT{name="TorusStableVersions"}%

## Torus Stable Version 1.0

### Tests

Several benchmark tests were run to ensure that this version of the code
functions correctly. Two geometries were used (disc benchmark and
molecular benchmark) and these were run using both the ompi and intelmac
configurations. Each combination of geometry and configuration was run
using debug flags and optimisation flags giving a total of 8 runs. The
ompi configuration was used to run the benchmarks using 4 MPI processes.
Files needed to run and verify the disc benchmark and molecular
benchmark can be found in the `benchmarks/disc` directory and
`benchmarks/molebench` respectively.

An additional requirement was that the compilation should complete
without any compiler warnings. The intelmac configuration used the g95
compiler and the ompi configuration used g95 as part of Open MPI. The
intelmac configuration used the compile flags `-Wall -Wno=140,141,112`
which adds additional warnings but suppresses two precision loss
warnings (140,141) and warnings about variables which are set but not
used (112). The ompi configuration additionally suppresses warning 155,
which relates to subroutine argument lists and is triggered by calls to
MPI routines. It was also necessary to suppress warning 151 in the fixed
format source files.

\-- Main.DavidAcreman - 02 Jul 2008
