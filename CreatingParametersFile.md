%META:TOPICINFO{author="BenAmberySmith" date="1423236894" format="1.1"
version="1.16"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Creating a parameters file

The parameters file basically consists of a list of keywords and
associated values. The keywords are case sensitive, and should appear as
the first non-whitespace characters on a given line of the input file.
The next non-whitespace characters should be the value associated with
that keyword. Characters after the keyword/value pair are ignored, and
lines that start with a \# or \! keyword are also ignored. Keywords may
appear in any order in the input file (although for clarity you will
wish to collect keywords referring to particular part of the model
together). This gives significant flexibility in formatting the TORUS
parameter file for maximum clarity. *Note that each unique keyword
should appear only once in the parameters file*. *Also note not to use
'Tab' for spacing when creating a parameters file*.

As an example say we have a keyword **nphotons** which we wish to assign
a value of 1000. We could write this as

`nphotons 1000`

as one line in the parameters file. But this doesn't contain any
comments to remind the user what this is for, so it may be better to
write

`nphotons 1000 ! The number of photons used to produce the SED`

The above is more user-friendly. We can also put comments on their own
lines, but make sure they start with a \# or a \! e.g.

    ! The following parameters describe the image
    nphotons 1000 ! The number of photons used to produce the SED
    imagesize 100  ! The linear image size in AU
    npixels 100   ! Produce a 100x100 pixel image
    noscat   T       ! calculate image without scattered light

The values associated with keywords may be integer, logical (T or F), or
floating point. Normally only one value is associated with each keyword,
although a limited number require an array of values (separated by
whitespace) e.g.

`sourceposition1 0. 12. 7. ! first source position in units of 10^10 cm`

Only a subset of keywords must be specified at run-time. Others will
take on a default value which is *normally* sensible. If a keyword is
not in the parameters file but it is required for the model the code
will exit and tell you that a particular keyword/value pair must be
specified.

TORUS will stop with a fatal error if a particular keyword appears more
than once in an parameters file. It will also report keywords that were
unused on input. To check your parameters file run TORUS with the word
"check" afterwards. This causes TORUS to read your parameters file then
exit, so that you can test for errors without actually running the
model.

Here is an example TORUS input parameter file for the Pascucci
circumstellar disc benchmark.

    ! Torus v2 parameter file for 2D benchmark disc
    ! See Pascucci et al, 2004, A&A, 417, 793
    
    dustphysics T   ! use dust microphysics
    
    radeq T  ! perform a radiative equilibrium calculation
    
    ! AMR grid parameters
    
    readgrid F   ! we aren't reading a grid, we will set one up from scratch
    writegrid F  ! we don't need to write out the AMR file - we just need SEDs
    amrgridsize 4.e6 ! the linear size of the top-level AMR mesh in units of 10^10 cm
    amr2d T  ! this is a 2d (cylindical) model
    
    ! grid smoothing switches
    
    smoothgridtau T  ! smooths the grid for optical depth, in order to resolve disc photosphere
    dosmoothgrid T   ! smooth the grid for jumps in cell refinement
    smoothfactor 3.0 ! make sure that neighbouring cells are not only one AMR depth apart
    
    
    ! Source parameters
    
    nsource 1  ! there is just one source
    radius1 1.  ! it has a radius of 1 solar radius
    teff1 5800.  ! the source effective temperature
    contflux1 blackbody ! the continuum flux is assumed to be a blackbody
    mass1 1.   ! the source has a mass of one solar mass
    sourcepos1 0. 0. 0  ! it is located at the grid centre
    
    ! Geometry specific parameters
    
    geometry benchmark  ! this is the Pascucci (2004) benchmark
    rinner 1. ! inner disc radius (AU)
    router 1000. ! outer disc radius
    height 125. ! disc scaleheight at 100 AU (in AU)
    rho 8.16136e-18  ! density at inner edge midplane (g/cc)
    
    ! Dust grain properties
    
    iso_scatter T      ! Assume isotropic scattering (assumed by benchmark)
    graintype1 sil_dl  ! Drain and Lee silicates
    amin1 0.12         ! minimum grain size (microns)
    amax1 0.1201       ! maximum grain size (microns)
    qdist1 0.01        ! power law index (flat)
    
    ! Output SEDs
    
    spectrum T   ! produce a spectrum
    
    ! SED parameters
    
    ninc 2               ! number of inclinations
    firstinc 12.5        ! the first inclination (degrees)
    lastinc 77.5         ! the last inclination (degrees)
    nphotons 500000      ! the number of photon packets in each SED
    filename test        ! the root of the output filename
    sised T              ! Write spectrum as lambda vs F lambda in SI units
    distance 2.25558e-8  ! Distance to observer
    sedlammin 0.12       ! minimum wavelength in SED file
    sedlammax 2000       ! maximum wavelength in SED file
    sedwavlin F          ! Linear spacing in SED file?

## Top level keywords

The basic architecture of the parameters file follows three stages. The
first is to setup up the AMR mesh, the second is to perform some physics
(radiative equilibrium, hydrodynamics etc) and the third is to produce
some outputs (dust continuum images, molecular line datacubes, Halpha
spectra etc). Here we describe the most important keywords for setting
up the model. Naturally each choice of grid setup, physics, and outputs,
leads to a further set of parameter keywords that must be specified,
which are detailed in the chapters that deal with the individual
physical models that can be computed.

## Setting up the AMR grid

There is a choice of AMR dimensionality and coordinate system. This is
done by setting one (and only one) of **`amr1d`** or **`amr2d`** or
**`amr3d`** to **`T`**. The standard 3-d cartesian grid is specified by

    amr3d T ! grid is three dimensional

and gives a grid of 2x2x2 cubes each of which can be further
sub-divided, leading to an AMR structure stored as an octree. Should
your problem contain a high degree of rotational symmetry then you may
wish to employ the 3-d cylindrical grid, specified as follows:

    amr3d T ! grid is three dimensional
    cylindrical T ! use cylindrical coordinates

In the cylindrical system x is radius, z is height and the third
dimension (phi) is azimuthal angle. Each cell in the grid can have
either four children (the cell is split in x and z but not phi) or eight
children (cell is split in x, z, and azimuthal extent).

Should your model be axisymmetric (such as a disc) the grid should be
specified as 2d, using

    amr2d T ! grid is 2-d cylindrical

which gives a quad-tree grid where x is the radius and z is height.
(Note that in the hydrodynamical case only the 2d geometry is a
cartesian surface).

One dimensional grids are specified by

    amr1d T ! grid is one dimensional

This provides an AMR bi-tree, where the x-coordinate becomes radius.
This is suitable for spherically symmetric models (the molecular
benchmark is an example of this type of mesh. (Note that in the
hydrodynamics case only the amr1d mode has x as a linear coordinate, not
a radius.)

The size of the AMR mesh is give by **`amrgridsize`** which refers to
the full extent of the root cell. The distance is given in units of
10^10 cm, which are the general code units for distance. The centre of
the AMR mesh is assumed to be at (0, 0, 0) for the three-d cases and
(r`amrgridsize/2, z=0) for the 2-d cylindrical mode. The centre of the
grid can be chosen by specifying one or more of ==amrgridcentrex=`,
**`amrgridcentrey`** and **`amrgridcentrez`**.

The cell depth in TORUS is measured from 1 for the root cell to N where
amrgridsize/(2^N) is the dimension of the smallest cell in the AMR mesh
. The grid is always split to a depth specified by **`mindepthamr`**
(default 5) and the maximum depth is set using **`maxdepthamr`** (which
defaults to 31). Note that the memory footprint of the AMR mesh is
strongly dependent on these two parameters, and these should be adjusted
with caution (and **`maxdepthamr`** should certainly *not* be revised
upwards, only downwards).

## Geometry

The **`geometry`** keyword specifies the type of model you wish to run,
be it a protostellar disc, a stellar wind, a Bonnor-Ebert sphere, etc
etc.

The following non-exhaustive list provides the most commonly used
geometries in TORUS:

| **Geometry** | **Description**
|

|            |                                                             |
| ---------- | ----------------------------------------------------------- |
| molbench   | The molecular benchmark test of xxxx                        |
| benchmark  | The Pascucci (2004) disc benchmark                          |
| shakara    | An alpha-disc                                               |
| ttauri     | magnetospheric accretion model                              |
| cmfgen     | Uses input opacities from Hillier's cmfgen code             |
| cluster    | Uses a cluster from Bate's SPH models as input              |
| theGalaxy  | Uses Dobb's SPH galaxy simulation as input                  |
| molcluster | Uses one of Bate's SPH simulations as input                 |
| wr104      | Spiral WR nebula model                                      |
| clumpyagb  | A clumpy AGB wind                                           |
| starburst  | A starburst simulation                                      |
| runaway    | Uses VH1 hydro simulation as input                          |
| protobin   | Protostellar binary formation model (a la Bate et al. 1995) |

Specifying a geometry usually defines a set of other keywords (such as
the disc scaleheight, the microturbulence etc etc) than must also be
assigned values. Specific cases are dealt with later in the manual.

## Physics

There are several different microphysical processes that may be
considered. Some of these can be considered simultaneously (e.g. dust
and photoionization, or dust and molecules). Some processes are mutually
exclusive (for example molecular physics and atomic physics). Setting
any of these keywords to true will then mean that a further subset of
keywords must be specified, which are detailed later.

| **Physics** | **Description**
|

|                  |                                                        |
| ---------------- | ------------------------------------------------------ |
| dustphysics      | This will include dust emission/absorption processes   |
| molecularphysics | This will include molecular opacities                  |
| atomicphysics    | Atomic physics (currently limited to H/He)             |
| photoionphysics  | Photoionization physics (H/He/C/N/O/S/Si/Ne etc)       |
| supernovae       | Supernovae feedback (end stage \>8 solar mass sources) |
| stellarwinds     | Stellar wind feedback (for massive stars)              |

## Type of calculation

Once the geometry has been specified, and the different microphysical
processes that need to be considered have been detailed, the user must
select the type of calculation they wish to perform:

  - Statistical equilibrium **`stateq T`** . Conduct a statistical
    equilibrium calculation by solving the rate equations. If you have
    **`molecularphysics T`** then an algorithm described in Rundle et
    al. (2010) is used. If **`atomicphysics T`** then a comoving frame
    algorithm is employed.

<!-- end list -->

  - Radiative equilibrium **`radeq T`**. This requires that
    **`dustphysics T`** and uses the Monte-Carlo radiative equilibrium
    method of Lucy (1999).

<!-- end list -->

  - Photoionization equilibrium **`photoion eq`**. Solves
    photoionization equilibrium including thermal equilibrium using a
    method similar to that of Ercolano xxxx. Dust may be included.

<!-- end list -->

  - Hydrodynamics **`hydrodynamics T`**. This solves hydrodynamics using
    a TVD scheme and superbee flux-limiter.

## Checking your parameters file

Once you have written a parameters file you can get Torus to check it
for you. Run the Torus executable with the word `check` afterwards,
optionally followed by the name of your parameters file (if it is not
called parameters.dat). For example you can use the command
`torus.openmp check mypar.dat` to check a parameters file called
`mypar.dat` using a torus executable called `torus.openmp`.

\-- Main.TimHarries - 07 May 2010
