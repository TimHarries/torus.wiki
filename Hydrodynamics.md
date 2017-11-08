%META:TOPICINFO{author="DavidAcreman" date="1379335875" format="1.1"
version="1.31"}% %META:TOPICPARENT{name="TorusUserManual"}%

# Hydrodynamics

TORUS performs hydrodynamics calculations using a Eulerian grid-based
algorithm. It is flux conserving, uses Rhie-Chow interpolation and is
total variation diminishing (TVD).

### How To Include Hydrodynamics

To perform a Hydrodynamics calculation, simply include the line

    hydrodynamics T

in your parameters.dat file. Because it only works using multiple
threads in a domain decomposition as outlined in [Running
photoionization models](PhotoionizationModels) you also need to include
the following:

    splitovermpi T

## Flux limiting

A flux limiter prevents the formation of oscillations near shocks,
whilst attempting to retain physical oscillations, in piecewise linear
schemes. Use of a flux limiter is turned on by default and there are a
number available for use:

| Limiter type | Notes                                              |
| :----------- | :------------------------------------------------- |
| superbee     | This is the default flux limiter                   |
| minmod       |                                                    |
| MC           |                                                    |
| fromm        |                                                    |
| vanleer      |                                                    |
| donorcell    | This is equivalent to turning the flux limiter off |

To select a specific flux limiter, include the following in your
parameters file:

    limitertype minmod

and replace minmod with whichever of the limiters you want in the table
above. Generally there should never be any need to use anything other
than the superbee, however the others (particularly donorcell) can be
useful when debugging and developing.

## Rhie Chow Interpolation

In a scheme where pressure is calculated by considering the difference
between the i+1th and i-1th cells we can be left with two decoupled
pressure fields. This gives rise to a "checkerboard effect" and
essentially leaves one with half the resolution that they are otherwise
computing. To get around this, as TORUS had to, one can use Rhie Chow
interpolation. This uses the pressure difference at a cell's own
interfaces, calculated by averaging with its neighbours and thus
removing any possibility of decoupling. Rhie-Chow interpolation is
turned on by default, but can be turned off by using the following:

    rhiechow F

## Boundary Conditions

Hydrodynamics models require boundary conditions. These must be
specified in order for your model to run. The following should be
specified as appropriate in your parameters file:

    xplusboundstring
    xminusboundstring
    yplusboundstring
    yminusboundstring
    zplusboundstring
    zminusboundstring

If you are running a 1D model then you only need to specify the x
boundaries, 2D models require specification of the x and z boundaries
and 3D models require all of them. These boundary specifiers should be
matched by your desired option for the boundary condition from one of
the following
strings:

|                 |                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------- |
| Boundary string | Notes                                                                                             |
| reflecting      | impinging material will be reflected from the boundary                                            |
| periodic        | material leaving through one boundary (e.g. +x) will re-appear at the opposite boundary (e.g. -x) |
| shock           |                                                                                                   |
| freeOutNoIn     | material is allowed to flow freely off the grid, but none is allowed to flow onto the grid        |
| constDenNoVel   | a constant density, zero velocity boundary. AKA a brick wall.                                     |
| inflow          | material streams onto the grid from the inflow boundary                                           |
| inflowGrad      | Apply a gradient to the material streaming onto the grid                                          |

an example use is as follows:

    xplusboundstring periodic

In order to use the inflow boundary condition with a gradient
(inflowGrad), you will need to specify along which axis there is a
gradient (e.g. in 3D is the gradient along the x boundary in the y or z
directions?). Do this by setting one of

    xslope 
    yslope 
    zslope 

to T or F in your parameters file. At present the gradients are geometry
specific and you cannot customise them in your parameters file. This
will be updated before too long.

## Artificial Viscosity

By default, artificial viscosity is turned on. You can turn it off by
including:

    useviscosity F

in your parameters file. And to provide a custom numerical value for the
artificial viscosity (default is 3.d0) use

    etaviscosity 9.d0

Where 9.d0 is whatever value you wish to use.

## Saving time and space in large calculations

Torus dumps vtu and grid files periodically throughout hydrodynamics
(and RHD) calculations. The vtu files are used for visualisation in
VisIt and the grid files are used as checkpoints from which the
calculation can be restarted. In long, high resolution calculations the
storage demands and time spent writing all of these files can be a
problem. In particular the grid files can get very large.

It is often the case that visualisation files are required more
frequently than restart checkpoints. By using the
\<verbatim\>vtuToGrid\</verbatim\> parameter you can specify the vtu to
grid file ratio.

If you had a parameters.dat file which dumps both grid and vtu files
every time t = 10, you could change

    tdump 10.0

to

    tdump 1.0
    vtuToGrid 10

then you will get the same number of .grid files as in the original but
10 times more vtu files. If you had

    tdump 10.0
    vtuToGrid 10

then you would get the same number of vtu files as in the original
parameters file but 10 time fewer .grid files.

\-- Main.ThomasHaworth - 13 Dec 2010

%META:FILEATTACHMENT{name="visit0005.png" attr="h" autoattached="1"
comment="" date="1302598244" path="visit0005.png" size="31477"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0004.png" attr="" autoattached="1"
comment="" date="1302598295" path="visit0004.png" size="37774"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0007.png" attr="h" autoattached="1"
comment="" date="1302598211" path="visit0007.png" size="60871"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="plots.jpeg" attr="" autoattached="1"
comment="" date="1303220348" path="plots.jpeg" size="35857"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Overshoot.tiff" attr="" autoattached="1"
comment="" date="1292587045" path="Overshoot.tiff" size="16236"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="khAMRmesh.mpeg" attr="" autoattached="1"
comment="" date="1306253521" path="khAMRmesh.mpeg" size="7012900"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="longsod2.mpeg" attr="" autoattached="1"
comment="" date="1306253579" path="longsod2.mpeg" size="23753926"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0008.png" attr="" autoattached="1"
comment="" date="1302598182" path="visit0008.png" size="33174"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Cells.png" attr="" autoattached="1"
comment="" date="1292503795" path="Cells.png" size="7090"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhosod2.mpeg" attr="" autoattached="1"
comment="" date="1306253552" path="rhosod2.mpeg" size="8133720"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="movie.mpeg" attr="" autoattached="1"
comment="" date="1306169211" path="movie.mpeg" size="31590806"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="REFLECTING.png" attr="" autoattached="1"
comment="" date="1292594881" path="REFLECTING.png" size="4069"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0333.png" attr="" autoattached="1"
comment="For reference: The grid used in the above movies"
date="1302194818" path="visit0333.png" size="39339"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="khAMRrho.mpeg" attr="" autoattached="1"
comment="" date="1306253502" path="khAMRrho.mpeg" size="8699715"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="AMRscalinglog.mpeg" attr="" autoattached="1"
comment="" date="1302192866" path="AMRscalinglog.mpeg" size="7022074"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="3DsodRho.mpeg" attr="" autoattached="1"
comment="" date="1307095121" path="3DsodRho.mpeg" size="3906245"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Overshoot.png" attr="" autoattached="1"
comment="" date="1292587082" path="Overshoot.png" size="13669"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="3Dsodmesh.mpeg" attr="" autoattached="1"
comment="" date="1307095142" path="3Dsodmesh.mpeg" size="8935239"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RC2.png" attr="" autoattached="1" comment=""
date="1292512972" path="RC2.png" size="24244" user="Main.ThomasHaworth"
version="1"}% %META:FILEATTACHMENT{name="periodic.png" attr=""
autoattached="1" comment="" date="1292595676" path="periodic.png"
size="5997" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="plots.tiff" attr="" autoattached="1"
comment="" date="1303220247" path="plots.tiff" size="17368"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="orangeHot.mpeg" attr="" autoattached="1"
comment="" date="1302683735" path="orangeHot.mpeg" size="5044405"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RC1.png" attr="" autoattached="1" comment=""
date="1292512494" path="RC1.png" size="22245" user="Main.ThomasHaworth"
version="1"}% %META:FILEATTACHMENT{name="visit0003.png" attr=""
autoattached="1" comment="" date="1302598277" path="visit0003.png"
size="37363" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="AMRlog.mpeg" attr="" autoattached="1"
comment="" date="1302192836" path="AMRlog.mpeg" size="5620302"
user="Main.ThomasHaworth" version="1"}%
