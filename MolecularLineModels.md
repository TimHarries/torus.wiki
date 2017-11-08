%META:TOPICINFO{author="ThomasHaworth" date="1465907676" format="1.1"
version="1.13"}% %META:TOPICPARENT{name="TorusUserManual"}%

# Molecular Line Transfer Calculations

Setting **`molecularphysics T`** in the parameters file will allow the
user to perform co-moving frame non-LTE molecular line calculations in
Torus. There are several keywords that **need** to be defined:
**`moleculefile`** defines the name of the molecule to for which level
populations are to be found and/or the expected emission to be
calculated for (e.g. **`co.mol`**)

## Level Population Calculations

If the user wishes to calculate statistical equilibrium level
populations for the molecule using the algorithm set out in Rundle
(2010) (by setting **`stateq T`** with **`molecularphysics T`**) then it
is recommended that the parameters file for TORUS includes sensible
values for at least the following
parameters:

|                    |           |                                                                                                         |          |         |
| ------------------ | --------- | ------------------------------------------------------------------------------------------------------- | -------- | ------- |
| Parameter          | Type      | Comment                                                                                                 | Range    | default |
| **`molAbundance`** | *real*    | Relative abundance of molecule : H\_2. Overridden by **`doChemistry`**                                  | 0-1      |         |
| **`vturb`**        | *real*    | Constant non-thermal turbulent velocity (\\kms)                                                         | 0 ~ 1    | 0.2     |
| **`tolerance`**    | *real*    | RMS Convergence level for level populations or standard error per pixel with adaptive pixel subsampling | (0-0.1\] | 0.01    |
| **`isinlte`**      | *logical* | Initialise molecular level populations assuming LTE                                                     | T/F      | T       |
| **`setmaxlevel`**  | *integer* | Manually set maximum number of levels to consider during convergence                                    | \>2      | 0       |

Notes:

**`molAbundance`** will be set to a constant by this parameter. There
are no geometry specific routines for setting the abundance of any
molecular species at the moment. There is a drop model for 13CO that can
be accessed by adding **`doChemistry T`**. Some geometries have their
own molecular abundance reading routines which will override this
default setting.

As for **`molAbundance`**, the **`vturb`** parameter adds a constant
non-thermal broadening parameter to the line profile function. Doing
anything more clever than this will require an extra function.

In addition to these recommended parameters there are a number of others
that can be set that turn on (off) some of the diagnostic information or
convergence enhancing code that has been written to make TORUS quick and
easy to
use...

|                         |           |                                                                                        |       |         |
| ----------------------- | --------- | -------------------------------------------------------------------------------------- | ----- | ------- |
| Parameter               | Type      | Comment                                                                                | Range | default |
| **`dongstep`**          | *logical* | Perform Ng acceleration steps at specified intervals                                   | T/F   | T       |
| **`plotlevels`**        | *logical* | Write VTK file of diagnostic data + level populations in *./plots*                     | T/F   | F       |
| **`outputconvergence`** | *logical* | Output files containing global relative change in level populations for each iteration | T/F   | F       |
| **`quasi`**             | *logical* | Use Sobol quasi-random number generator to determine ray direction and frequency       | T/F   | F       |
| **`usedust`**           | *logical* | Includes continuum emission/absorption from dust                                       | T/F   | F       |
| **`densitysubsample`**  | *logical* | Interpolate density where possible in order to make smoother image                     | T/F   | F       |

After each non-fixed ray iteration a restart dump is written out and
this dump can be used to restart a level population calculation. To
restart a molecular line level population calculation set the parameter
**`restart T`** in the parameters file and also set **`readgrid T`** and
specify the name of the dump file using the **`inputfile`** parameter.
The name of the restart dump will be the molecule name with `_grid.grid`
appended. The **`restart`** parameter only needs to be used when
restarting a molecular line calculation and shouldn't be used when
restarting other types of calculation.

## Creating Data Cubes

Once you have calculated the level populations for the molecule you are
interested in you can then use Torus to generate a synthetic
observation. This will be in the form of a data cube with two spatial
axes and one velocity (wavelength) axis. To tell Torus to generate a
data cube put **`datacube T`** in your parameters file. In molecular
calculations the observer is initially looking along the y-axis, with a
default viewing vector (0,1,0). The viewing vector is adjusted using the
parameters `rotateviewaboutx` and `rotateviewaboutz` which rotate in a
clockwise rotation with respect to the axis direction. The viewing
vector, and other information about the cube, are written to a file
called `imageparams.dat`.

The intensity data cube can be written as intensity, flux or brightness
temperature by specifying the `datacubeunits` parameter as `intensity`,
`flux` or
`tb`.

|                        |                                                                    |                  |
| ---------------------- | ------------------------------------------------------------------ | ---------------- |
| Parameter              | Comment                                                            | Default          |
| **`datacube`**         | Generate a data cube                                               | F                |
| **`maxVel`**           | Maximum velocity in data cube                                      | Required         |
| **`minVel`**           | Minimum velocity in data cube                                      | \-maxVel         |
| **`npixels`**          | Number of pixels                                                   | Required         |
| **`imageside`**        | Spatial size of cube                                               | Size of AMR grid |
| **`rotateviewaboutz`** | Rotate the observer's viewing vector about the z-axis              | 0.0              |
| **`densitysubsample`** | Interpolate density where possible in order to make smoother image | F                |
| **`wanttau`**          | Write optical depth to a FITS file                                 | F                |

## ALMA

Although historically torus datacubes have worked on pretty much any
software (GAIA, DS9 etc.) CASA, the software required to produce
synthetic ALMA observations, is a lot more picky about fits headers (it
caused TJHaworth a week or so of pain). It requires frequency spectral
axes and is also picky about intensity units. I think it also requires
astronomical (e.g. RA/DEC) spatial axes.

To make this easy, I've implemented a parameter (defaulting to F) that
will give you casa-friendly cubes

\== ALMA T ==

in your input deck will give you cubes with spectral axes of Hz, RA/DEC
spatial axes and intensities in Jy/pixel. You can also specify

\== RA ==

\== DEC ==

to change the reference pixel location for the spatial axes. This will
give you cubes that definitely work with CASA, you are welcome to try
other things (e.g. if you want to try galactic coordinates) but I have
no idea if CASA will actually like them.

I'll upload some notes on postprocessing torus datacubes with CASA
shortly.

\-- Main.DavidRundle - 02 Sep 2010
