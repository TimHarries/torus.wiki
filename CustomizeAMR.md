%META:TOPICINFO{author="DavidAcreman" date="1379513917" format="1.1"
reprev="1.10" version="1.10"}%
%META:TOPICPARENT{name="TorusUserManual"}%

## Customizing the AMR grid

Any problems, contact Tom Haworth (<haworth@astro.ex.ac.uk>).

The computational grid can automatically adapt to provide improved
resolution for lower computational cost than refining the entire grid.
This can be applied to both models that use hydrodynamics and those that
perform photoionization calculations iteratively.

To use the adaptive mesh simply have mindepthamr and maxdepthamr set to
different values in the parameters file and it will be used by default.
If you want to only refine, unrefine, or neither (i.e. a fixed staggered
grid) then simply use one or both of the following:

    dorefine F
    dounrefine F

these are set to T by default.

### Grid initiation

The starting grid cell configuration for a given model is hardwired into
the code. You can also modify the initial grid to capture the initial
density configuration by adding:

    gridshuffle T

to your parameters file.

BUG WARNING: At present this only works when the difference between your
minDepthAMR and maxDepthAMR is EVEN. For example, you can use min 4, max
6 or min 4, max 8, or min 5, max 7 however min 4 max 7 would fail. I
don't know why this is yet.

### Options for hydrodynamic's models

There a number of options for refining the AMR grid in models that
incorporate hydrodynamics. By default the grid refines and unrefines
based on the density gradient. The gradient limit before refinement can
be set using

    amrtolerance <dble>

To refine cells that contain mass exceeding the limit of 10\*\*-5 solar
mass, include:

    refineonmass T

in the parameters file. The limit for this mass can be specified using

    masstol <dble>

It is also possible to refine the grid by considering the temperature,
rhoe, speed and ionization fraction gradients via:

    refineontemperature T
    
    refineonrhoe T
    
    refineonspeed T
    
    refineonionization T

The allowed gradient limit can be specified using the following:

speed

    amrspeedtol <dble>

temperature

    amrtemperaturetol <dble>

energy

    amrrhoetol <dble>

and ionization fraction

    amrionfractol <dble>

for each of which the default value is 1.d-3.

### Shock Capturing

Shocks are identified by looking at the ration in pressure gradients
over two cells to the pressure gradient over 4 cells. If this ratio is
greater than 1/3 then refinement will occur. This uses a modified
version of the flattening identifier from Fryxell et al (2000, ApJ ,
131, 273) .

To include this in your models, add:

captureshocks T

to the parameters file. At present this is turned off by default.

### Coarse To Fine Flux Interpolation

When advecting from a coarse cell into two finer ones, the ambient flux
gradient can be used to modify the fine cell incoming fluxes and capture
the flow more fully. This is enabled by default, however it can be
turned off by specifying:

    fluxinterp F

### Options for radiative transfer models

At present the grid will only refine adaptively between iterations for
domain decomposed photoionization models. To do this, include

    dophotorefine T

In the parameters file.

At the end of each iteration, the gradient in ionization fraction will
be used to assess whether or not the grid should be refined. Be sure to
include

    refineonionization T

too or nothing will happen. Again, you can modify amrionfractol in the
parameters file to change the ionization fraction gradient over which
the AMR grid will refine.

\-- Main.ThomasHaworth - 15 Aug 2011
