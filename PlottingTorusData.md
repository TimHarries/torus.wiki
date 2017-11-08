%META:TOPICINFO{author="AliciaAarnio" date="1282839648" format="1.1"
reprev="1.7" version="1.7"}% %META:TOPICPARENT{name="TorusUserManual"}%
TORUS used to produce graphical output using internal PGPLOT calls, but
these calls have now been removed in order to increase TORUS
portability.

## Plotting images

### VTK files

Output of grid data for plotting may now be made using calls to vtk\_mod
subroutines, which produce [VTK format
files](http://www.vtk.org/pdf/file-formats.pdf). VTK files produced by
Torus on the fly
include:

|                  |                                                                             |  |          |                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------- |  | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **`filename`**   | **Description**                                                             |  | lucy.vtk | Overwritten with each Lucy iteration, contains crossings, deltat, dust1, etacont, etaline, fixedtemp, mesh\_quality, rho, tau, and temperature. |
| bias.vtk         | Contains: chiline, mesh\_quality, and temperature.                          |
| beforesmooth.vtk |                                                                             |
| aftersmooth.vtk  | Contains: inflow, mesh\_quality, rho, temperature, and velocity\_magnitude. |
| rho.vtk          | Contains: inflow, mesh\_quality, rho, temperature, velocity\_magnitude.     |

VTK files can be plotted with the [VisIt Visualization
Tool](https://wci.llnl.gov/codes/visit/). You may also like to try
[paraview](http://www.paraview.org/).

### FITS images

See the [Dust Continuum Models](DustContinuumModels) section (subsection
"Calculating Images") for more information on how to produce image
files. The [SAO DS9](http://hea-www.harvard.edu/RD/ds9/) GUI can be used
to plot FITS files.

To view spectral line profiles, the program
[kvis](http://www.atnf.csiro.au/computing/software/karma/) handles data
cubes (output as described in the [atomic line transfer
calculations](AtomicLineTransferCalculations) section) effectively. The
following is an example of the fits output of an atomic line transfer
model run:

  - KvisScreenShot1: \<br /\> \<img src="%ATTACHURLPATH%/open.PNG"
    alt="open.PNG" width='523' height='616' /\>

Clicking **View** will open this window:

  - KvisScreenShot2: \<br /\> \<img
    src="%ATTACHURLPATH%/viewcontrol\_line.PNG"
    alt="viewcontrol\_line.PNG" width='462' height='273' /\>

Once **Profile Mode** is changed from "none" to any other option, a
profile viewing window will pop up (see next image for example). To view
spectral lines wherever your cursor is, choose "line" as the profile
mode, and be sure the "track cursor" box is checked. As you move the
mouse around the main display window, the line profile will auto-update
in the profile window.

  - KvisScreenShot3: \<br /\> \<img
    src="%ATTACHURLPATH%/profilewindow.PNG" alt="profilewindow.PNG"
    width='617' height='545' /\>

**Auto V Zoom** scales the intensity axis on the fly depending on where
your cursor is; uncheck this (and click **Unzoom**) to fix the y axis
display to the full range. To adjust the display settings in the profile
window, click **Overlay** and select "axis labels." This box will pop
up:

  - KvisScreenShot4: \<br /\> \<img
    src="%ATTACHURLPATH%/dessingcontrol.PNG" alt="dessingcontrol.PNG"
    width='346' height='355' /\>

Once "enable" is checked, select display settings as desired.

#### Additional notes

  - To generate a box average of the spectral line in a given region,
    change **Profile Mode** to "box average," and middle click-drag
    (alt+click-drag on macs) to define a rectangular region on the
    image. After a moment, the averaged line profile within your defined
    region will appear in the profile window.

<!-- end list -->

  - **kvis** can also generate movies- click **Movie** in the view
    control window. The default setting is for the X-Y plane to be the
    "slice direction," with the movie progressing through z values in
    the data cube (in our case, velocities).

<!-- end list -->

  - The scroll wheel on the mouse can be used to zoom in/out in the main
    display window, and control+left click-drag can be used to define a
    rectangular zoom area in the image.

## Plotting spectral energy distributions

The creation of .dat files containing spectra is described
[here](DustContinuumModels) (subsection Calculating SEDs). SEDs can be
plotted using IDL with relative ease (will attach sample code here
soon).

\-- Main.AliciaAarnio - 26 Aug 2010

%META:FILEATTACHMENT{name="dessingcontrol.PNG" attr="" autoattached="1"
comment="KvisScreenShot4" date="1282838387" path="dessingcontrol.PNG"
size="13724" user="Main.AliciaAarnio" version="1"}%
%META:FILEATTACHMENT{name="profilewindow.PNG" attr="" autoattached="1"
comment="KvisScreenShot3" date="1282838362" path="profilewindow.PNG"
size="22567" user="Main.AliciaAarnio" version="1"}%
%META:FILEATTACHMENT{name="viewcontrol\_line.PNG" attr=""
autoattached="1" comment="KvisScreenShot2" date="1282838336"
path="viewcontrol\_line.PNG" size="14791" user="Main.AliciaAarnio"
version="1"}% %META:FILEATTACHMENT{name="open.PNG" attr=""
autoattached="1" comment="KvisScreenShot1" date="1282838288"
path="open.PNG" size="67534" user="Main.AliciaAarnio" version="1"}%
