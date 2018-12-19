# Galactic Plane Surveys

## Overview

Torus can be used to generate synthetic Galactic Plane Surveys (GPS),
which produces data cubes in l-b-v co-ordinates (Galactic longitude,
Galactic latitude, velocity). The process is based on the ray tracing
method used to generate synthetic molecular line observations but in the
GPS case the observer is placed inside the model grid and a series of
diverging ray traces are performed (rather than the parallel ray traces
used in the far-field case). The ray tracing method is not subject to
Monte-Carlo noise but at the cost of not representing scattering
processes. At the time of writing this module is used with SPH data as
input and produces either 21cm or CO data cubes as output. When using
SPH data the geometry should be **`theGalaxy`** to ensure that
velocities at octal corners are set up.

To generate a GPS data cube set **`datacube T`** and **`internalView
T`** in the parameters file. For a 21cm cube set **`h21cm T`** or for a
CO cube use **`molecularphysics T`**. If you want to generate a CO cube
assuming LTE then set **`setupMolecularLteOnly T`** in the parameters
file.

Next you need to describe the size and axis ranges of the data cube.
These parameters are summarised in the following table

| **Parameter**   | **Default value** | **Description** |
|-----------------|-------------------|-----------------|
| centrevecx      | None              | Galactic longitude of the centre of the cube |
| centrevecy      | None              | Galactic latitude of the centre of the cube  | 
| npixels         | None              | Number of pixels in l and b dimensions       |
| imageside       | None              | Size of cube in the latitude (b) dimension (degrees) |
| cubeaspectratio | 1.0               | Aspect ratio (l/b)                           | 
| maxVel          | None              | Maximum velocity channel (km/s)              |
| minVel          | -maxVel           | Minimum velocity channel (km/s)              | 
| nv              | None              | Number of velocity channels                  |

A number of parameters are required to describe where the observer is
located (i.e. location within the Torus grid), and what velocity the
observer is given. If **`obsVelFromGrid`** is true then Torus will set
the observer's velocity to the value found on the AMR grid at the
observer's location. This value can be modified by specifying one or
more of **`intDeltaVx`**, **`intDeltaVy`** and **`intDeltaVz`** which
are added to the observer's velocity. If you want to specify the
observer's velocity yourself then set **`obsVelFromGrid F`** and give
the required values in **`intDeltaVx`**, **`intDeltaVy`** and
**`intDeltaVz`**.

| **Parameter** | **Default value** | **Description** |
| --------------| ------ | ---------------------------- |
| intPosX       | 0.0    | x-postion of observer        |
| intPosY       | 2.2e12 | y-position of observer       |
| intDeltaVz    | 0.0    | Additional x-velocity (km/s) |

There are some parameters which describe how the ray trace is carried
out. Setting **`densitysubsample T`** makes Torus use a linear
interpolation to calculate the density at a given location within a grid
cell. The result is a smoother looking data cube but at the expense of
increased run time. If the grid resolution is very high, or the spatial
resolution of the data cube is low, the ray traces may undersample the
variability of the grid. In this case you can set nSubpixels to a number
greater than 1, to make Torus do multiple ray traces along slightly
different directions, when calculating a pixel in the data cube. If you
want to increase the line width by adding a specified "turbulent"
velocity then this can be set using the vturb parameter. If this is not
added then the line width will be the thermal line width.

| **Parameter**    | **Default value** | **Description** | 
|------------------|-------------------|------------------|
| densitysubsample | False             | Use a linear interpolation to determine density |
| nSubpixels       | 1                 | Number of ray traces per pixel | 
| vturb            | 0.0               | Turbulent velocity (km/s) |

Lastly there are some parameters to control the data cubes which are
written out. `datacubefile` specifies a suffix (e.g. gal.fits) which
makes up the last part of the data cube filename; a prefix is added to
describe what is in the file. There are two parameters which enable
additional output. **`splitCubes`** writes out the positive and negative
components of the ray trace separately, which is relevant when looking
for self-absorption, and **`wantTau`** writes out an optical depth cube.

| **Parameter** | **Default value** | **Description** |
|---------------|-------------------|-----------------|
| datacubefile  | None              | File name suffix | 
| splitCubes    | False | Write out positive and negative components separately | 
| wantTau       | False | Write out optical depth cube |

## Column density calculations

Setting **`nv 1`** causes Torus to run in a mode where it calculates
three different column densities, rather than data cubes. This is
designed to work for runs with chemistry where there is information on
molecular hydrogen fraction and CO abundance. Separate FITS files are
written containing H2 column density (prefix nCol*H2*), CO column
density (prefix nCol*CO*) and a third file (prefix nCol\_) which
contains the column density of either HI or total hydrogen (depending on
the value of convertRhoToHI).

## Runs with chemistry

If you are using an SPH run with chemistry information then some care is
needed when setting the values of **`convertRhoToHI`** and
**`sphWithChem`**. If you are generating a 21cm cube then use
**`convertRhoToHI T`** and **`sphWithChem F`**; this uses HI density for
calculating emissivity and opacity but does not store CO information. If
you are generating CO cubes then use **`convertRhoToHI F`** and
**`sphWithChem T`**; this stores CO data but doesn't convert total
density to HI density (which is better for density sub-sampling). When
calculating column density only (i.e. the **`nv 1`** option) then use
**`sphWithChem T`** to store CO data and set **`convertRhoToHI`**
according to what you require in the third column density file.

## Particle file

In addition to the data cubes Torus will also write out a file
containing additional information mapped on to the SPH particles. This
file is called `particle_dI.dat` and contains information on which l-b-v
point in the data cube the particle is associated with. There is also
information on what effect this particle had on the radiative transfer
calculation (the change in intensity due to the grid cell which contains
the particle) to enable material associated with self-absorption to be
identified. The `particle_dI.dat` file can be read with `asplash` and
the `columns` file written by Torus will ensure that splash can
correctly identify the columns in the file.

## Recommended build options

Several large modules are not required for Galactic plane survey runs so
it is recommended to build with **`atomic=no hydro=no photoion=no
xray=no`**. This will reduce the memory use slightly, due to excluding
statically allocated octal components, and reduce the time taken to
build an executable.