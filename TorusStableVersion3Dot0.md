%META:TOPICINFO{author="DavidAcreman" date="1375700400" format="1.1"
version="1.13"}% %META:TOPICPARENT{name="TorusStableVersions"}%

# Torus v3.0.0

Torus v3.0.1 can be checked out from the repository by running

    svn co https://repository.astro.ex.ac.uk/torus/tags/torus3.0.1

If you check out the tagged version and make changes please don't commit
them back to the tag, as this is meant to be a fixed snapshot (see the
[svn book](http://svnbook.red-bean.com/en/1.6/svn.branchmerge.tags.html)
for more information on tags in subversion). If there are bug fixes for
version 3 then we can add them to the `version3` branch and then tag as
version 3.0.x.

The version number has gained an extra digit so it is now of the form
x.y.z. The idea is that the first digit (x) changes when there is a
major change which breaks backwards compatibilty; in this case the
change is to the way the dust fraction is specified. The second digit
(y) changes when there is a new version branch taken from the trunk. The
last digit (z) is used to denote minor changes on a stable version
branch (i.e. bug fixes to a stable version).

## Bug fixes

### 3.0.1

Fix image file names in phaseloop\_mod which had reverted back to
version1 style.

## To Do List

### Before tagging version 3.0.0

  - \<strike\>Check/fix the KnownProblems (TJH,DMA)\</strike\>

<!-- end list -->

  - \<strike\>Add complexity (the Dirac machine) to build\_torus.sh
    (DMA)\</strike\>

<!-- end list -->

  - \<strike\>Add Intel MPI correctness checking for tests on Zen
    (DMA)\</strike\>

<!-- end list -->

  - \<strike\>Make sure that copy\_torus.sh can generate a useable
    executable. (DMA)\</strike\>

### After version is tagged (tagged at revision 4118)

  - \<strike\>Update TorusFiles to be consistent with version
    3\</strike\>

<!-- end list -->

  - \<strike\>Repeat the TorusWithOpenmp tests (DMA)\</strike\>

## Test results and timings

All the tests with timings shown ran and passed. Domain decomposed tests
(cylinder\_image\_test, gravtest, gravtest\_2d, HII\_regionMPI and
hydro) only run on MPI configurations. The restart test was not run on
Zen as it relies on the disc benchmark completing
first.

|                         |                      |                           |          |                       |              |                  |                 |                    |           |               |           |             |              |
| ----------------------- | -------------------- | ------------------------- | -------- | --------------------- | ------------ | ---------------- | --------------- | ------------------ | --------- | ------------- | --------- | ----------- | ------------ |
|                         | **angularImageTest** | **cylinder\_image\_test** | **disc** | **disc\_cylindrical** | **gravtest** | **gravtest\_2d** | **HII\_region** | **HII\_regionMPI** | **hydro** | **molebench** | **nbody** | **restart** | **sphbench** |
| gfortran, openmp, debug | 1m 9s                | \-                        | 35m 58s  | 357m 42s              | \-           | \-               | 56m 36s         | \-                 | \-        | 9m 55s        | 0m 5s     | 9 m 36s     | 3m 16s       |
| gfortran, openmp, fast  | 0m 39s               | \-                        | 30m 29s  | 281m 1s               | \-           | \-               | 24m 29s         | \-                 | \-        | 4m 37s        | 0m 4s     | 6m 4s       | 1m 2s        |
| gfortran, MPI, fast     | 1m 7s                | 53m 53s                   | 29m 5s   | 323m 58s              | 1m 42s       | 0m 17s           | 70m 49s         | 52m 38s            | 0m 24s    | 13m 25s       | 0m 4s     | 9m 23s      | 2 m 38s      |
| gfortran, hybrid, fast  | 0m 38s               | \-                        | 20m 34s  | 305m 45s              | \-           | \-               | 28m 36s         | \-                 | \-        | 13m 56s       | 0m 4s     | 5m 58s      | 1m 2s        |
| ifort, openmp, debug    | 2m 6s                | \-                        | 38m 58s  | 345m 52s              | \-           | \-               | 80m 54s         | \-                 | \-        | 9m 33s        | 0m 10s    | \-          | 7 m 46s      |
| ifort, MPI, debug       | 1m 10s               | 71m 6s                    | 12m 23s  | 111m 33s              | 2m 29s       | 0m 42s           | 33m 2s          | 195m 7s            | 1m 35s    | 6m 58s        | 0m 8s     | \-          | 7 m 46s      |
| ifort, hybrid, debug    | 1m 25s               | \-                        | 19m 11s  | 153m 42s              | \-           | \-               | 31m 42s         | \-                 | \-        | 6m 0s         | 0m 9s     | \-          | 7m 46s       |
| ifort, openmp, fast     | 0m 24s               | \-                        | 9m 56s   | 71m 43s               | \-           | \-               | 8m 2s           | \-                 | \-        | 2m 1s         | 0m 8s     | \-          | 1m 13s       |
| ifort, hybrid, fast     | 0m 20s               | \-                        | 5m 33s   | 43m 33s               | \-           | \-               | 5m 42s          | \-                 | \-        | 2m 24s        | 0m 12s    | \-          | 1m 13s       |

Tests with ifort were run on Zen using version 12.1 of the Intel Fortran
compiler and version 4.0.3 of the Intel MPI library. "openmp" used 12
OpenMP threads on one node; "MPI" used 24 MPI processes on two nodes;
"hybrid" used two MPI processes on two nodes, each with 12 OpenMP
threads. The "openmp" configuration should be around a factor of two
slower than the others simply because it used half the number of cores.
The tests were run in the queue with exclusive access to the compute
nodes so these timings should be reliable. To add MPI checking I edited
the checked out version of Torus to uncomment the required line in the
Makefile. This is picked up by the run\_torus\_test\_zen.sh script which
works with a previously checked out working copy.

Test with gfortran were run on getafix using gfortran 4.6.2 and OpenMPI
1.4.4. Coverage with the gfortran, MPI configuration (ompiosx system)
was 31%. These were runs may have been affected by other work running on
getafix so there will be some variability in the timings.

\-- Main.DavidAcreman - 15 Mar 2013

%META:FILEATTACHMENT{name="coverage\_sorted.dat"
attachment="coverage\_sorted.dat" attr="" comment="Coverage in the
version 3 tests." date="1375356974" path="coverage\_sorted.dat"
size="5281" stream="coverage\_sorted.dat" user="Main.DavidAcreman"
version="1"}%
