%META:TOPICINFO{author="DavidAcreman" date="1385727172" format="1.1"
version="1.18"}% %META:TOPICPARENT{name="TorusUserManual"}%

# Dust Continuum Models

## Introduction

Torus uses the radiative-equilibrium method of Lucy (1999) to calculate
dust temperatures for arbitrary distributions of dust illuminated by
multiple radiation sources. New users should read and become familiar
with the photon-packet algorithm described in Lucy's paper. The
following chapter details the input keywords required to compute a
radiative-equilibrium model and to calculate emergent SEDs and images.
Some pitfalls and gotchas are also described which should help the
novice user.

## Describing the size and chemistry of the dust

The dust grain size distribution and chemistry must be specified using
keywords if **`dustphysics T`** is set. An arbitrary number of different
grain sizes and chemistries can be listed by the keyword **`ndustype`**,
which requires an integer value. The minimum grain size (in microns) is
set using **`amin`**, the maximum using **`amax`** the power-law index
as **`qdist`**.

    graintype1 draine_sil ! Draine (2003) silicates
    grainfrac1 0.01         ! 1:100 dust:to:gas mass ratio
    amin1 0.1         ! minimum grain size (microns)
    amax1 1.0       ! maximum grain size (microns)
    qdist1 3.5        ! power law index (a^-3.5) 

The following table gives details of the different grain chemistries
currently
coded:

|                 |                 |  |             |                               |
| --------------- | --------------- |  | ----------- | ----------------------------- |
| **`graintype`** | **Description** |  | draine\_sil | Draine (2003) silicate grains |

Alternatively you can provide your own grain optical constants in a text
file. This file must have three space-delimited columns (Wavelength
(microns), Real part of n, imaginary part of n). Comments starting in
the first column with a hash symbol are ignored. You must also specify
the density of the grain material in grams per cc.

    graintype1 mygrains.dat 
    graindensity1 3.5 ! density of grain material in grams/cc 
    grainfrac1 0.01         ! 1:100 dust:to:gas mass ratio
    amin1 0.1         ! minimum grain size (microns)
    amax1 1.0       ! maximum grain size (microns)
    qdist1 3.5        ! power law index (a^-3.5) 

## Setting up the initial conditions for the Lucy iterations

There are several keywords associated with the numerics of the Lucy
algorithm that can be tweaked, but for which the default values will
usually give satisfactory results. The number of photon packets is by
default set to be 10 times the number of grid cells (in order to provide
adequate sampling of the radiation field in each cell), but this can be
adjusted using the **`nlucy`** keyword.

Solving radiative equilibrium satisfactorily requires adequate spatial
resolution, and this is particularly important for the transition
between optically thin and optically thick regions (such as the surface
of a disc or the inner radius of a dust shell). If **`smoothgridtau`**
is set to true in the input file an iterative sweep is performed over
the grid comparing the optical depth across a given cell (at a given
wavelength) with those of its neighbours. If one of the cells has an
optical depth of greater than **`taumax`** and its neighbour has an
optical depth of less than **`taumin`** then the more optically thick
cell is split. The sweep is performed at wavelengths between
**`lambdasmooth`** and the maximum wavelength under consideration
(normally 2 millimetres). The **`dosmoothgrid`** parameter may also be
set. This invokes a smooth that ensures that the size ratio of
neighbouring cells does not exceed **`smoothfactor`** (by default 3).
Large differences in cell AMR depths for adjacent cells can lead to
numerical problems, so it is a good idea to have **`dosmoothgrid T`** in
your input file.

## On convergence

Lucy's method is an iterative one, that will gradually converge towards
radiative equilibrium. Since the method is a Monte-Carlo one the
temperatures of cells will have noise associated with them, so
convergence must be defined in a statistical sense. It should be
remembered that the more photon packets that are run, the better the
temperature estimate will be, and the more likely it is that cells with
propagate into optically thick regions. However for some models, such as
a canonical T Tauri star disc, the optical depths to the midplane are
such that the chance of an individual photon packet penetrating to the
midplane are vanishingly small, and even very large numbers of photon
packets will leave such cells 'undersampled'. Undersampled in this
context means that the number of photons passing through a given cell is
smaller than **`mincrossings`**, so the algorithm cannot be used to
adequately estimate the mean intensity for that cell. At the end of a
particular iteration there may be some volumes within the grid that
contain many such undersampled cells. Torus employs the diffusion
approximation in these regions, using the surrounding cells that do have
well-sampled radiation fields as a boundary condition. The use of the
diffusion approximation is controlled by a number of keywords that are
initialised using sensible defaults: Cells with a Rosseland optical
depth **`taudiff`** are always part of the diffusion calculation. Cells
that are **`diffdepth`** from the effective surface of the structure
(e.g. the disc) are always in the diffusion zone.

The iterative scheme proceeds as follows. The photon packets are run
through the grid, and the new temperatures are calculated (either from
the MC estimators or the diffusion approximation). The number of
undersampled cells is found (these are cells that have been sampled by
fewer than **`mincrossings`** photon packets and yet have a Rosseland
optical depth of less than **`taudiff`**). If the percentage of
undersampled cells is greater than **`lucy_undersampled`** then the
number of photon packets is doubled for the next iteration. The
convergence criterion considers the emissivity of the dust. If the
percentage change of the emissivity is less than one percent compared to
the previous iteration then the Lucy algorithm finishes. The file
**`lucy_convergence.dat`** provides detailed information on an
iteration-by-iteration basis of the convergence of the radiative
equilibrium.

## Common pitfalls

Here we list some common problems:

  - If **`mincrossings`** is set too small then the MC estimator for the
    radiation-field, and therefore the temperature etc for some cells
    can be very noisy, and although the percentage of undersampled cells
    is small the error on the dust emissivity will be large and the
    convergence criterion will never be triggered.

<!-- end list -->

  - Dust sublimation. If your inner disc radius is too small then the
    dust temperature at the inner disc can exceed the dust sublimation
    temperature. In order to ensure you have a consistent inner disc
    temperature you should set **`vardustsub T`** in your model, while
    will invoke the routines to systematically produce the correct inner
    disc shape.

## Calculating SEDs

Once the radiative-equilibrium is complete one can produce spectra
across an arbitrary wavelength region at an arbitrary resolution
(although fundamentally the resolution of the spectrum is limited by the
resolution at which the grain refractive indices were originally
computed). The SEDs can be output for a variety of units. To produce a
spectrum set **`spectrum T`** in the input file, along with
**`filename`**, which is the name for your SED file. Setting **`sed T`**
will produce a lambda vs lambda \* F\_lambda file. The wavelength range
of the SED will run from **`sedlammin`** to **`sedlammax`** with
**`sednumlam`** points. Note that the wavelength spacing is normally
logarithmic (**`sedwavlin T`** will produce linearly spaced wavelength
points). The SED production is Monte-Carlo in nature (this allows for
anistropic scattering and polarization to be computed), so one can
specify the number of photon packets used **`nphotons`** (this number of
packets is divided up evenly amongst the number of wavelength bins, so
the higher your resolution the more packets you need for the same
signal-to-noise).

The observer distance is set using **`distance xx`** where `xx` is the
distance from the grid origin to the observer in units of parsecs.

For non-spherical geometries the SED will be inclination dependent and
torus can produce a series of SEDs for different inclinations. The
number of inclinations is specified using **`ninc`** and the individual
inclinations can then be specified as an array

    ninc 4    ! the number of inclination 
    inclinations 0. 30. 60. 90. ! the different inclinations in degrees

or as a range of values separated in uniform steps of cosine inclination

    ninc 4    ! the number of inclination 
    inclinations 0 .. 90. ! the range of inclinations in degrees

Alternatively you can specify the first and last inclinations (again
separated in uniform steps of cosine inclination)

    ninc 4 ! the number of inclinations
    firstinc 0. ! the first inclination
    lastinc 90. ! the last inclination

If you want even spacing in inclination angle, rather than cos
inclination, set `sedcosspaced F` in the parameters file.

The output filenames are then inclination dependent, with **`_incxx`**
appended to **`filename`** where `xx` is the inclination of that model
in degrees. Ancillary files are also output: stellar\_direct is the
spectrum produced photons that arrive at the observer directly from the
stellar photons. The stellar\_scattered spectrum arises solely from
stellar photons that are scattered one or more times towards the
observer. thermal\_direct is the spectrum of photons that are emitted by
the disc and arrive without scattering at the observer.
thermal\_scattered are photons produced by dust that have been scattered
one or more times before arriving at the photosphere.

For 3D geometries the SED will depend on a second angle (in addition to
the inclination). A position angle can be set using the `firstPA` and
`lastPA` parameters which results in evenly sampled angles between
`firstPA` and `lastPA` over `ninc` steps. To scan through position
angles, whilst keeping the inclination constant, just set `firstinc`
equal to `lastinc`. Non-zero position angles will result in **`_PAxx`**
being appended to **`filename`** where `xx` is the position angle of
that model in degrees. Alternatively you can use the `posangs` parameter
to specify a list of angles or a range, in the same way that the
`inclinations` parameter is used. If you are specifying both
inclinations and position angles then this should be done using the same
method (e.g. if you use the `inclinations` parameter then the position
angles should be specified using `posangs`).

## Calculating images

Images are calculated using the same code that produces the SEDs. First
one must set **`image T`** in the input file. Torus can produce a
sequence of images. In order to do this set **`nimage xx`** where
**`xx`** is the number of images and append each keyword with the
appropriate image number. The observer distance is set using **`distance
xx`** where `xx` is the distance between the observer and the grid
origin in parsecs. The name of the image file is set via the
**`imagefile`** keyword and the wavelength of the monochromatic image is
set by **`lambdaimage`** where the units of wavelength is angstroms. The
**`nphotons`** keyword allows one to control the signal-to-noise of the
image.

The axis units of the fits images are set using **`imageaxisunits xx`**,
where **`xx`** can be au, pc, cm or arcsec, (the default is au).
**`imagesize`** sets the size of one side of the (square) image in the
same units as the image axes (the default size is the maximum linear
size of the grid). **`npixels`** defines the number of pixels along one
side of the image (i.e. the image has npixels-squared pixels in total).
The size of the images is controlled by **`imagesize`** but can be
overridden for one or more images, for example **`imagesize3`** changes
the size of the third image. By default images are square but this can
be changed using the **`imageaspect`** keyword. The y-axis is of size
**`imagesize`** with **`npixels`** pixels, but the x-axis size and
number of pixels will be scaled by **`imageaspect`**.

For a single image the observer's viewing angle is set by
**`inclination`** (in degrees) and **`positionangle`** (once again in
degrees). If the inclination and position angle are zero then the
observer will be looking down the z-axis of the grid. The inclination
angle moves the viewing vector in the x-z plane and the position angle
rotates the viewing angle about the z-axis. Hence inclination
corresponds to the polar angle in a [spherical co-ordinate
system](http://mathworld.wolfram.com/SphericalCoordinates.html) and
position angle corresponds to the azimuthal angle. When generating
multiple images the **`inclination`** and **`positionangle`** keywords
can be used to specify values which apply to all images, but they can be
overridden e.g. **`inclination3 45.0`** sets the inclination of the
third image to 45 degrees.

The centre of the image will be the origin of the Torus co-ordinate
system, unless you specify otherwise. **`imagecentrex`** and
**`imagecentrey`** can be used to move the centre of the image (units
are Torus units i.e. 10^10 cm). For multiple images a number can be
appended to specify offsets for individual images e.g. `imagecentrex3`.

    nimage 2
    
    imagefile1 onemicron.fits
    lambdaimage1 10000.
    npixels1 256
    inclination1 60.
    
    imagefile2 twomicron.fits
    lambdaimage2 20000.
    npixels2 256
    inclination2 60.

## Output files

As well as the images and SEDs the radiative equilibrium calculation
produces some diagnostic files.

  - **`tune.dat`** This file contains timing information on various
    stages of the calculation, and may help you judge how long a
    particular model is going to take to run, and may help with
    code/system optimization.

<!-- end list -->

  - **`convergence_lucy.dat`** This file stores details of each
    iteration of the Lucy algorithm. The columns are the iteration
    number, the mean, maximum and minimum changes in the temperature in
    the grid at the end of the that iteration, the percentage of "bad"
    cells (those that are deemed to have an undersampled radiation field
    while not being in the diffusion regime), the dust emissivity in cgs
    units, and the same in units of the source luminosity, the maximum
    fractional change in temperature across all cells, and finally the
    number of photon packets used in that iteration. Remember the code
    is looking for a less than 1% change in the dust emissivity between
    iterations for convergence.

<!-- end list -->

  - **`albedo.dat`** The dust albedo computed for the dust mixture. The
    column description is given in the file header.

<!-- end list -->

  - **`info_grid.dat`** Details about the size, depth, number of cells
    etc in the AMR grid

<!-- end list -->

  - **`lucy.vtk`** Visualization data for the grid output at the end of
    each iteration.

<!-- end list -->

  - **`lucy_grid_tmp.dat`** The grid is dumped after each iteration in
    case the code crashes, the computer goes down, or there's a nuclear
    attack etc.

\-- Main.TimHarries - 07 May 2010
