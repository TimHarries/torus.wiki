%META:TOPICINFO{author="DavidAcreman" date="1509365009" format="1.1"
version="1.59"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Torus development plans

### To do for Torus 4.0

  - Torus should make an intelligent guess at where the data directory
    is in the event that the `TORUS_DATA` environment variable is
    undefined. When Torus is built we should find the data directory
    either in the build directory or in `../torus`.

<!-- end list -->

  - Setting the viewing angle for data cubes, images and SEDs is treated
    differently by different modules. This has lead to confusion so we
    should be consistent about the way this is handled.

### To do (sometime)

  - Parallelise/vectorise the SPH to grid mapping. Partially complete:
    works with gfortran but not with the Intel compiler (DMA 30/10/17).

<!-- end list -->

  - Add a domain decomposed restart test to the test suite.

<!-- end list -->

  - Minor developments will probably be required to get from SPH
    inputfile to photoionization or non-LTE molecular line transport
    calculations. THaw working on this with DMA
      - Photoionization (working ish).
      - molecular line transport (not working at all at present when
        starting from SPH)

<!-- end list -->

  - THaw is working with Barlow, Bisbas and Yates on coupling torus with
    a healpix algorithm so that we can do photoionization/hydro/pdr
    modelling/whatever self consistently.
      - This functionality is undergoing testing and debuggin but is
        almost ready.

<!-- end list -->

  - Make torus "x-ray enabled".
      - Inner shell photoionization
      - Compton scattering
      - Additional/improved atomic data (Fe, Ar, Mg)
      - \<strike\>A simplified version that uses an ionization
        parameter\</strike\>

<!-- end list -->

  - Move all AMR utility routines (findSubcellLocal etc etc) to an
    amr\_utility module and trim down size of amr\_mod

<!-- end list -->

  - Check for uncalled routines and commented out code (e.g.
    mieDistPhaseMatrix.f90 contains code listed as obsolete).

<!-- end list -->

  - Move source files into a src directory (care required with
    makedepends). Alternatively do we want to move the data directory to
    its own repository? The data directory is rather large and is slow
    to check out from svn. (DMA)

### Done

  - \<strike\>Allow aspect ratios other than unity for molecular\_mod
    data cubes (DMA)\</strike\>

\<strike\>

  - Modify test script to allow a specific branch/tag/revision to be
    tested (DMA). Committed in revision 4306.

\</strike\>

\<strike\>

  - Write a makefile for the gui. No need - just required using qmake
    and a couple of small tweaks to the code (DMA)

\</strike\>

\<strike\>

  - Enable the binary SPH reader to handle CO, if present (DMA).
    Committed in revision 4197.

\</strike\>

### Done for version 3.0

  - \<strike\>Separate out grid and vtu dumps. E.g. dump 10 vtus for
    every grid. This is important for dynamic calculations at higher
    resolution where regular snapshots are useful but storage quickly
    becomes a problem.\</strike\>

\<strike\>

  - Make the transition to Torus version 2. molebench is currently
    failing with version 2.

<!-- end list -->

  - Check for duplicate entries in the parameters file and stop if any
    are found.

<!-- end list -->

  - Check for unused entries in the parameters file and issue a warning
    for each one found.

<!-- end list -->

  - Make sure that one, but only one, of amr1d, amr2d, and amr3d is
    specified.

<!-- end list -->

  - For SPH configurations add a check which compares the grid mass with
    SPH particle mass. May need to be careful if the grid is a
    sub-domain of the SPH particles though.

\</strike\>

  - \<strike\>Generalise the SPH-like geometries. Items specific to
    theGalaxy geometry should be removed from generic routines. The
    `sphonepercell` and inclination/position angle parameters should
    work when setting up a grid without generating a cube.\</strike\>

\<strike\>

  - Check whether nrutil.f90 and nrtype.f90 are suitable for inclusion
    in a publicly released version of Torus.

\</strike\>

  - \<strike\>Tidy and document the CVS archive (DMA: included in v3
    plans). There are some files which are not be required as part of a
    Torus build: e.g. integratePath.safe, xgridmpiboot, test directory,
    irreg\_grid\_data\_class, boltzman123.f, runtorus.csh tio\_mod-
    should they be kept?\</strike\>

<!-- end list -->

  - \<strike\>Tidy the build process. There are lots of SYSTEMS in the
    Makefile - this could be simplified. One approach is to have
    standard optimisation and debug flags for a particular compiler and
    specify the compiler name (e.g. g95 system). This should suffice for
    desktop-type systems but when running on more complicated systems
    (particularly where high levels of optimisation are required) there
    could be specific a SYSTEM which the user sets up. DMA: we now have
    gfortran, ifort, g95 and nagfor systems in the makefile along with a
    section for machine specific builds\</strike\>

<!-- end list -->

  - \<strike\>Check for any useful compiler flags (e.g. extra debugging
    info, more optimisations like ipo) and document. Experience suggests
    that flags which enable vectorisation don't help - would O2 be a
    better default optimisation level? \</strike\>

\<strike\>

  - Write Torus user guide on the Wiki.

<!-- end list -->

  - Get Torus working with g95, gfortran, ifort and nagfor. The next
    stable version tests could replace g95 with nagfor and add
    zensingle.

<!-- end list -->

  - There are many warnings with nagfor and ifort -warn.

\</strike\>

\<strike\>

  - Allow the test script to use a local directory rather than check out
    Torus from CVS (useful for testing changes).

<!-- end list -->

  - Move the CVS archive off pinky and onto one of the new servers
    (remember to update the instructions on building Torus). Could also
    move to subversion which should be easier for external access to
    Torus.

\</strike\>

  - \<strike\>Check and update the list of known problems. Some of these
    may be fixed by now. DMA: included in v3 plans\</strike\>

\<strike\>

  - Use coverage analysis (e.g. from gcov) to check which parts of the
    code are exercised by the test suite.

<!-- end list -->

  - Make sure all subroutine argument lists are checked at compile time.
    For subroutines in modules this will be done automatically, however
    there are still some subroutines which are not in modules (the
    -gen-interfaces option in ifort does this too).

<!-- end list -->

  - Drop support for NDF output.

<!-- end list -->

  - Convert fixed format files to free format (intersection source
    form?).

<!-- end list -->

  - Can we USE mpi rather than include mpi.h? This may provide some
    extra error checking - need to look into this.

\</strike\>

\<strike\>

  - USE statements. If module B USEs module C and module A uses module B
    then A implicitly USEs C. Do the modules actually USE what they need
    to or are there still some of these second order dependencies
    around? The build process is quicker and simpler if these USE
    statements are correct. In the longer term how do we want to handle
    scoping - should Torus be more OO?

\</strike\>

\<strike\>

  - The AMR grid can overflow memory if it splits too much. It may be
    possible to trap this using the c\_sizeof intrinsic from F2003.

\</strike\>

\<strike\>

  - Do we want an alternative output format to ASCII VTK files?

\</strike\>

\<strike\>

  - unix\_mod and kind\_mod link in different versions of the files
    depending on the SYSTEM. unix\_mod could be standardised with
    POSIX/F2003/stub calls (depending on the compiler). It may be
    possible to use selected\_real\_kind to write a portable kind\_mod
    but MPI types would need to be handled correctly.

<!-- end list -->

  - 2D disc, hydro and HII region benchmarks are now working with
    version 2.

<!-- end list -->

  - Remove docs directory from CVS archive and move the build
    instructions onto the Wiki.

<!-- end list -->

  - Drop library builds for daily test as SPH-Torus will be frozen at
    v1.

\</strike\>

\-- Main.DavidAcreman - 26 Apr 2010
