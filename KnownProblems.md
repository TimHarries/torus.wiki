%META:TOPICINFO{author="DavidAcreman" date="1505144594" format="1.1"
version="1.79"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Known Problems

This page is for recording any known problems with Torus

### Current problems

  - Some octal components are statically allocated and don't need to be
    (DMA)

<!-- end list -->

  - \<strike\> The make depend script fails with recent versions of perl
    due to defined(@array) which is no longer valid (see
    <http://perldoc.perl.org/functions/defined.html>). Perl 5.22 doesn't
    work but perl 5.18 does. Can be fixed by simply removing the defined
    function but need to check this works on older perls
    (DMA).\</strike\> Fixed at r4989.

<!-- end list -->

  - Grids dumped with multiple grid copies in the photoionisation appear
    to be corrupted (THaw)

<!-- end list -->

  - The domain decomposed HII region benchmark has problems with some
    OpenMPI versions (photon packets not counted correctly and an MPI
    deadlock). Versions 1.6.3 and 1.8.1 work correctly, versions 1.8.2,
    1.8.3, 1.8.5 and 1.10.0 do not work correctly. (DMA)

<!-- end list -->

  - Images from photoion and phase loop are opposite way up. This
    behaviour changed at r4292. (DMA)

<!-- end list -->

  - \<strike\>PDF version of User Guide cannot be accessed as the link
    redirects to the astrophysics home page (Reported to CEMPS helpdesk
    on 8/8/2016, DMA). \</strike\>

<!-- end list -->

  - torus-3DPDR definitely works on gcc v 4.7.2 and definitely fails on
    v 4.6.2

<!-- end list -->

  - The default case when reading in dust files does not prepend the
    data directory to the file name, which can cause confusion as it is
    inconsistent with the other case options. In general it is not easy
    to see how to link the files in the data directory with the
    parameter file options which control the case statement (DMA).

<!-- end list -->

  - Build fails if svnversion command is not available as this is run by
    the Makefile

<!-- end list -->

  - `dusttogas` is only used with the shakara geometry so it should
    probably be moved in to the geometry specific section of
    inputs\_mod. Update: `dusttogas` isn't used at all so could be
    removed (at r4585) (DMA)

<!-- end list -->

  - reading 2D domain decomposed grid written by 2x2 decomposition
    doesn't read in correctly with 4 x 4 decomposition

<!-- end list -->

  - Synthetic images generated using photoionAMR\_mod and multiple grid
    copies are blank. (THaw)

<!-- end list -->

  - Restarting a ttauri geometry doesn't seem to work. globalDiscWind
    needs to be set up and there may be other things.

### Fixed after V3

  - \<strike\>gfortran 4.9.3 and later generate an internal compiler
    error when building phaseloop\_mod using OpenMP. I've opened a bug
    report ([67311](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=67311))
    on the GCC bug tracker. (DMA)\</strike\> phaseloop was modified at
    r4867 to avoid this problem.

<!-- end list -->

  - \<strike\>Using the spline kernel, when setting up a grid from SPH
    particles, appears to be broken (DMA). Fixed at r4538\</strike\>

<!-- end list -->

  - \<strike\>More recent versions of gfortran generate warnings with
    `-Wall` (the test suite uses 4.6.2 and builds with `-Wall
    -Werror`).\</strike\>

<!-- end list -->

  - \<strike\>Galactic Plane l-b-v cubes appear to be tilted when viewed
    with gaia, but appear OK in kvis. (DMA) Fixed by ensuring the
    reference pixel is at b=0\</strike\>

<!-- end list -->

  - \<strike\>Timings in tune.dat are sometimes negative. This is due to
    wrapping in the results from the system\_clock intrinsic and needs a
    [fix](http://www.hpcx.ac.uk/support/documentation/UserGuide/HPCxuser/Porting_Codes.html#SECTION00072100000000000000))
    (DMA). Fixed at r4543\</strike\>

<!-- end list -->

  - \<strike\>Density sub-sampling does not work with the angular image
    test. It appears that cornerRho becomes invalid at some point
    between the grid being split and the grid being finalised. (DMA)
    Fixed at revision 4386.\</strike\>

<!-- end list -->

  - \<strike\>Restarting molecular calculations needs to tested as it is
    not clear whether it is working correctly (DMA).\</strike\>
      - \<strike\>The number of rays written out to restart.dat is not
        used as nrays is always reset to 1000. Fix committed at
        r4225\</strike\>
      - \<strike\>The random seed written to restart.dat appears is
        always zero. `iseedpublic` is never set to the random seed. Fix
        committed at r4225\</strike\>
      - \<strike\>After a restart the iterations are \>3 times faster
        (4m32s for 1024 rays before restart vs 1m19s for 1000 rays
        afterwards for 32 node hybrid run). The nsplit octal component
        is not being written to the readstart dump and consequently
        there are only 2 samples per cell following a restart. Fix
        committed at r4228\</strike\>

\<strike\>

  - There is potentially inconsistent logic in angularImage\_mod. There
    are two places where the line width is chosen to be either
    thermal+vturb or molmicroturb. The first time selects based on
    thermalLineWidth, the second time selects based on h21cm. This
    should use the same logical. Also check corresponding code in
    molecular\_mod. (DMA) Committed at 4198

\</strike\>

### Fixed for V3

  - \<strike\>The disc benchmark is generating warnings about
    unallocated corner velocities in phaseloop. (TJH)\</strike\>

<!-- end list -->

  - \<strike\>Dust types listed in the User Guide are not consistent
    with what is in the code (TJH)\</strike\>

<!-- end list -->

  - \<strike\>Opacities in albedo01.dat (and similar) are larger than
    those in albedo.dat as the former are not multiplied by the dust
    fraction. (TJH)\</strike\>

<!-- end list -->

  - \<strike\>OpenMP speed up is poor for the 2D disc benchmark (see
    TorusWithOpenmp). (DMA)\</strike\>

<!-- end list -->

  - \<strike\>Version 1.2 tests showed some panics in disc\_cylindrical
    when traversing the grid but only when optimisation flags were used
    (not with debug flags). They did not prove to be fatal so the test
    was passed. It is not currently clear if this is due to a Torus
    problem or a g95 optimisation problem. Using `-O0` gets rid of the
    problem but it is present with `-O1` or higher. Also seen in v1.3
    tests. (DMA)\</strike\>

<!-- end list -->

  - \<strike\>gfortran OpenMP with -O3 failed the 2D disc benchmark at
    v1.3. Optimisation flags and OpenMP cause problems with gfortran so
    the OpenMP build switches off optimisations.(DMA)\</strike\>

<!-- end list -->

  - \<strike\> SEDs from the 2D disc benchmark degrade when large
    numbers of MPI processes are used. The table below shows results
    from the 2D disc benchmark run on 8, 16 and 32 nodes with 8 MPI
    processes per node. (TJH)

| Number of Nodes | Difference (%) at 12.5 degrees | Difference (%) at
77.5 degrees | | 8 | 6.75 | 8.96 | | 16 | 7.77 | 9.20 | | 32 | 11.27 |
10.75 |

Looked into this further:

| Number of procs | Difference (%) at 12.5 degrees | Difference at 77.5
degreees | | 128 | 8.41 | 9.47 | | 64 | 7.17 | 8.71 | | 32 | 7.42 | 8.82
| | 16 | 7.04 | 8.65 |

10x as many photons in
SED

|                 |                                |                             |
| --------------- | ------------------------------ | --------------------------- |
| Number of procs | Difference (%) at 12.5 degrees | Difference at 77.5 degreees |
| 128             | 6.90                           | 7.94                        |
| 64              | 7.06                           | 8.30                        |
| 16              | 6.77                           | 8.09                        |

BUG IDENTIFIED - loop not conserving photon packets for small
(npackets/nprocs). After bug fix - original number of photons

| Number of procs | Difference (%) at 12.5 degrees | Difference at 77.5
degreees | | 128 | 7.01 | 8.64 | | 64 | 6.93 | 8.16 | | 32 | 6.94 | 8.77
| | 16 | 6.91 | 8.58 | \</strike\>

  - \<strike\>The user guide lists ifort as a valid SYSTEM for building
    but it is not in the Makefile (DMA)\</strike\>

<!-- end list -->

  - \<strike\>segfault in phaseloop if the grid does not contain the
    origin (DMA)\</strike\>

<!-- end list -->

  - \<strike\>SPH to grid conversion is seg faulting when there is a
    sink particle and discardsinks is false (found by Matthew's MPhys
    students, November 2012).\</strike\>

<!-- end list -->

  - \<strike\>Input variable teff is not set in v2 which means that most
    of the grid%lCore values are junk. Are teff and grid%lCore used for
    anything? If so teff should be set, if not they can be
    removed.\</strike\>

<!-- end list -->

  - \<strike\>cline is limited to 80 characters which truncates long
    lines resulting in an end of internal file error (DMA)\</strike\>

\-- Main.DavidAcreman - 02 Jul 2008
