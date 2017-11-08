%META:TOPICINFO{author="DavidAcreman" date="1243259950" format="1.1"
reprev="1.9" version="1.9"}%
%META:TOPICPARENT{name="TorusStableVersions"}%

# Torus Stable version 1.2

## Applications

### Galaxy HI imaging (Dave A.)

This version of Torus should be able to produce an image of an external
galaxy (e.g. M33) and should also be able to produce an image as seen by
an observer internal to the galaxy. The first of these uses code in
molecular\_mod to do the imaging and the second uses angularImage\_mod
with the intensityAlongRay subroutine from molecular\_mod. This
application also requires the SPH to grid conversion code.

### SPH-Torus disc (Dave A.)

The Torus subroutine should be able to be linked with the SPH code and
run a non-self gravitating disc. This requires SPH to grid conversion
and the lucy algorithm.

## Testing

There are two groups of tests to be carried out. Firstly the standard
benchmarks and secondly a number of tests specific to the applications
which we want to use this version for.

### Benchmarks

The following benchmarks are used in the Torus test suite

1.  2D disc
2.  3D Cylindrical polar disc (MPI only)
3.  Molebench
4.  Hydro (MPI only)
5.  HII region (maybe MPI only?)

Systems to test on are

1.  intelmac
2.  ompi
3.  zen

Each system can be run with or without debug flags giving 6 possible
system/flag combinations.

### Other tests

1.  Generate a simulated HI image of M33 and test re-reading a
    previously generated grid (Dave A.)
2.  Generate a simulated HI image as seen by an internal observer and
    test re-reading a previously generated grid (Dave A.)
3.  Check that the SPH disc benchmark compiles and runs. The SEDs will
    not pass the test but the code should run sucessfully (Dave A.)

## To do

1.  Get rid of compiler warnings (Dave A, Tim, Dave R)
2.  Add Torus version number in output and add to grid file (warn if
    versions do not match).
(Tim)

## Test results

### Benchmark results

| System             | HII\_region | disc | disc\_cylindrical |  hydro  | molebench | sphbench |
| :----------------- | :---------: | :--: | :---------------: | :-----: | :-------: | :------: |
| zen debug no       |    Pass     | Pass |       Pass        |  Pass   |   Pass    | Pass \*  |
| zen debug yes      |    Pass     | Pass |       Pass        |  Pass   |   Pass    | Pass \*  |
| ompi debug no      |    Pass     | Pass |     Pass \*\*     |  Pass   |   Pass    | Pass \*  |
| ompi debug yes     |    Pass     | Pass |       Pass        |  Pass   |   Pass    | Pass \*  |
| intelmac debug no  |    Pass     | Pass |      Not run      | Not run |   Pass    | Not run  |
| intelmac debug yes |    Pass     | Pass |      Not run      | Not run |   Pass    | Not run  |

\* The sphbench SEDs do not pass the test of being within 10% of the
benchmark value, due to representing the disc with only 1e5 particles.
In order for sphbench to pass it has to run successfully and produce
SEDs, but the SEDs do not need to pass the 10% test.

\*\* There are some panics seen when traversing the grid but Torus is
robust enough to cope, so this is still a pass. They are not seen when
debug flags are
enabled.

### Benchmark timings

| System             | HII\_region |   disc   | disc\_cylindrical | hydro  | molebench | sphbench |
| :----------------- | :---------: | :------: | :---------------: | :----: | :-------: | :------: |
| zen debug no       |    5m 1s    |  10m 7s  |     117m 19s      |  22s   |  12m 58s  |  17m 3s  |
| zen debug yes      |   26m 2s    | 24m 44s  |     300m 44s      | 1m 17s |  88m 47s  | 49m 50s  |
| ompi debug no      |   26m 47s   | 28m 34s  |     403m 27s      |  37s   |  65m 31s  | 47m 59s  |
| ompi debug yes     |   58m 59s   | 67m 33s  |     767m 21s      | 1m 34s | 177m 45s  | 120m 40s |
| intelmac debug no  |   79m 5s    | 90m 14s  |        \-         |   \-   | 196m 34s  |    \-    |
| intelmac debug yes |  168m 52s   | 237m 41s |        \-         |   \-   | 600m 14s  |    \-    |

### Other tests

The version 1.2 code can generate an M33 style external galaxy HI cube,
including restarting from an existing grid. The internal view also works
successfully.

\-- Main.DavidAcreman - 30 Oct 2008
