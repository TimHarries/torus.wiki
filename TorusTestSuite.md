%META:TOPICINFO{author="DavidAcreman" date="1505304431" format="1.1"
reprev="1.14" version="1.14"}%
%META:TOPICPARENT{name="CodeDevelopment"}%

## Torus Test Suite

### Daily tests

Daily tests are run on post-zen using script
`/home/torustest/bin/run_torus_test.sh`. This is run as a cron job under
the torustest user account. If you need to make a change to the daily
test then you should edit `/home/torustest/bin/run_torus_test.sh` and
also update `benchmarks/scripts/run_torus_test.sh` in the repository so
that we have a record of changes.

### Adding a new test

1 Add a directory to the `benchmarks` directory in the repository. This
directory needs to contain the parameters file and a program or script
which checks the results of the test to determine whether the test has
passed or failed. If the test needs small input files or known good
output to compare against these can be included in this directory.
Larger files will need to be hosted elsewhere to avoid the repository
becoming too big. 1 Find the `run_torus_test_suite` function in the
`run_torus_test.sh` script. You will need to add a section to this
function to run the test and the subsequent check. The check should send
its results to a log file which can be examined in the next step. Some
tests only run in the MPI configuration (i.e. if they use domain
decomposition) and others will run in all three configurations (Openmp,
MPI and hybrid). There is a function called `run_dom_decomp` which
starts a domain decomposed run with the specified number of MPI
processes. 1 Find the `check_results` function in the
`run_torus_test.sh` script. This function runs after all the tests have
completed and it determines whether the suite as a whole has passed or
failed. You will need to add a section to this function to determine
whether your new test has passed or failed based on the results of the
checking program/script run in the previous step. 1 Replace
`/home/torustest/bin/run_torus_test.sh` with your updated version which
includes your new test. This will be picked up the next time the daily
tests run. 1 If the new script works correctly then commit it to
`benchmarks/scripts/run_torus_test.sh` in the repository

### Benchmarks

Benchmark tests are available in the **`benchmarks`** directory in the
repository.

| **Name** | **Description** | **Domain decomposed?** | | HII\_region |
HII region Lexington benchmark | No | | HII\_regionMPI | HII region
Lexington benchmark | Yes | | angularImageTest | l-b-v data cube
generation | No | | cylinder\_image\_test | Imaging using
photoionAMR\_mod | Yes | | disc | 2D circumstellar disc | No | |
disc\_cylindrical | 3D circumstellar disc | No | | gravtest | 3D
multigrid gravity solver | Yes | | gravtest\_2d | 2D multigrid gravity
solver | Yes | | hydro | Shock tube | Yes | | image\_fluxMPI | ??? | Yes
| | molebench | Molecular benchmark | No | | molebench/restart | Restart
of molecular physics model | No | | narrowLineRegion | ??? | Yes | |
nbody | N body solver | No | | radhydro | ??? | Yes | | rainbow | ??? |
No | | restart | Test restart from grid file | No | | sphbench | SPH to
grid conversion using ASCII read | No | | sphToGridBinary | SPH to grid
conversion using binary read. Includes chemistry | No |

The script used for running the benchmarks in the daily test suite and
stable version tests is **`benchmarks/scripts/run_torus_test.sh`**. Run
this script with `-h` to see the help message.

### Test matrix

For the tests used in version 3.0.0 testing see TorusStableVersion3Dot0.

| **System** | **Parallelism** | **Compiler** | **Test**
|||||||||||||

|           |                        |          |             |                |         |         |       |           |                       |          |              |       |          |         |                  |
| --------- | ---------------------- | -------- | ----------- | -------------- | ------- | ------- | ----- | --------- | --------------------- | -------- | ------------ | ----- | -------- | ------- | ---------------- |
| ^         | ^                      | ^        | HII\_region | HII\_regionMPI | 2D disc | 3D disc | hydro | molebench | cylinder\_image\_test | gravtest | gravtest\_2D | nbody | sphbench | restart | angularImageTest |
| gfortran  | OpenMP                 | gfortran | D,S         | X              | D,S     | S       | X     | D,S       | X                     | X        | X            | D,S   | D,S      | D,S     | D,S              |
| ompiosx   | MPI (OpenMPI)          | gfortran | D,S         | D,S            | D,S     | S       | D,S   | D,S       | D,S                   | D,S      | D,S          | D,S   | D,S      | D,S     | D,S              |
| ompiosx   | MPI (OpenMPI) + OpenMP | gfortran | D,S         | X              | D,S     | S       | X     | D,S       | X                     | X        | X            | D,S   | D,S      | D,S     | D,S              |
| zen       | MPI (Intel)            | ifort    | S           | S              | S       | S       | S     | S         | S                     | S        | S            | S     | S        | X       | S                |
| zensingle | OpenMP                 | ifort    | S           | X              | S       | S       | X     | S         | S                     | X        | X            | S     | S        | X       | S                |
| zen       | MPI (Intel) + OpenMP   | ifort    | S           | X              | S       | S       | X     | S         | S                     | X        | X            | S     | S        | X       | S                |

Tests marked D run in the daily test and tests marked S are stable
version tests. Domain decomposed benchmarks require 3 or 9 MPI processes
and only run for MPI (not OpenMP or hybrid) configurations; an X
indicates that the test is not suitable for this SYSTEM as it is a
domain decomposed test.

### Coverage

The parts of Torus which are exercised by the benchmarks can be
determined using [gcov](http://gcc.gnu.org/onlinedocs/gcc/Gcov.html).
Coverage statistics are generated by the daily test suite.

\-- Main.DavidAcreman - 06 Sep 2010
