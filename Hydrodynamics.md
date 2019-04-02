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

It is often the case that visualisation files are required more frequently than restart checkpoints. By using the `vtuToGrid` parameter you can specify the vtu to grid file ratio.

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