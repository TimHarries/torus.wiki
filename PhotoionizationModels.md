%META:TOPICINFO{author="TomDouglas" date="1449137774" format="1.1"
reprev="1.15" version="1.15"}%
%META:TOPICPARENT{name="TorusUserManual"}%

# Photoionization Models

## Domain Decomposed Photoionization Models

Domain decomposed photoionization models are run using multiple
processors (threads). The computational domain is split into equal sized
subdomains, each of which is handled by an individual thread. An
additional thread is also required to perform governing operations. At
present models can be run using one of the following:

| Dimensionality | Nthreads |                              Description |
| :------------- | :------- | ---------------------------------------: |
| 1D             | 3        |  grid split into 2 plus 1 control thread |
| 2D             | 5        |  grid split into 4 plus 1 control thread |
| 2D             | 17       | grid split into 16 plus 1 control thread |
| 3D             | 9        |  grid split into 8 plus 1 control thread |
| 3D             | 65       | grid split into 64 plus 1 control thread |

There is an automatic check in place, so if you do not use one of the
above then the model will not run.

The initial generation of photon packets is performed by the governor
rank. This stores photon packets that are ready in a stack until there
is a predefined number ready to send to the appropriate domain thread.
The domain thread then receives the stack and starts processing photons
as outlined above. In the event that a photon packet crosses the
boundary between two computational domains, it is added to a "to send
stack" that is owned by the domain rank. Similarly to before, once this
to send stack reaches a predefined size it will be sent to the
neighbouring thread. Photon packets are communicated in these stacks to
reduce the number of times that threads have to communicate with one
another, as this can significantly improve the computation time.

To run domain decomposed photoionization models, simply include:

    splitovermpi T
    photoionphysics T
    photoioneq T

in the parameters file.

You will also have to ensure that you are actually trying to run the job
in parallel. If you are using zen, see the zen wiki.

## The Stack Limit

Photon packets are communicated between threads in stacks to reduce the
communication overhead. By default a single stack size is used for all
threads, this can be specified using:

    stacklimit xx

It is also possible to use a different stacklimit for each MPI thread.
To do this include:

    customstacks T
    numMPIthreads xx
    
    stacklimit 200
    
    stacklimarray0 100
    stacklimarray21 50
    stacklimarray33 50

where \<verbatim\>numMPIthreads\</verbatim\> is the number of mpi
threads, \<verbatim\>stacklimit\</verbatim\> acts as the default for
unspecified threads and \<verbatim\>stacklimarray\</verbatim\> followed
by the thread number gives the specified value for that thread.

Any questions or problems, email <haworth@astro.ex.ac.uk>

### An Important Note

The domain decomposed photoionization routine now uses buffered sending
between threads. This requires the specification of a buffer size that
is difficult to predetermine and cannot be modified within a single
iteration. If the buffer size is exceeded then your job will crash and
give the following in your stderr\_torus file (when not in debug
    mode):

    [cli_1]: aborting job:Fatal error in MPI_Bsend: Invalid buffer pointer, error stack:
    MPI_Bsend(184).......: MPI_Bsend(buf=0x647c680, count=200, dtype=USER<struct>, dest=2, tag=41, MPI_COMM_WORLD) failed
    MPIR_Bsend_isend(338): Insufficient space in Bsend buffer; requested 100800; total buffer size is 504475t

You will then have to manually increase the buffer size from its default
of 5000 photon stacks (not packets) in the buffer. To do this include

    bufferCap 100

in your parameters file, replacing 100 with whatever number of stacks
you want available space for in the buffer. This issue should not arise
very often, if at all.

## Monochromatic Models (domain decomposed models only)

You can run monochromatic models by including

    monochromatic T

in the parameters file. This uses photons with energy (13.6 +
10\*\*-5)eV only.

## On The Spot Approximation

To neglect the diffuse field (photons due to recombination events),
include the following in your parameters.dat file:

    nodiffuse T

it otherwise treated by default.

## Simplified Thermal Calculation

You can implement a faster, simplified thermal calculation. This should
only really be used for Hydrogen only models, since it assigns
temperature by interpolating between pre-assigned "fully ionized" and
"fully neutral" gas temperatures. TORUS uses 10000K and 10K for these
states respectively. To use this simplified thermal calculation,
include:

    quickthermal T

in your parameters file.

## Variance Reduction

You can improve your signal to noise by propagating more ionizing
photons (energy \> 13.6eV, wavelength \< 912Angstrom) and weighting them
accordingly to restore the correct result. This can now be automatically
applied to any spectrum that you use by specifying:

    biasToLyman T

in the parameters file. By default, this VR is turned off. If you want
to customise the extent to which the bias takes place, simply use the
following in the parameters file:

    biasMagnitude 100.d0

and vary 100.d0 to whatever you want it to be. Note that biasMagnitude =
1.d0 is the same as running the non VR model.

Caution should always be exercised when using VR techniques.

If you want to check that your photons are still reproducing the correct
spectrum, use:

    binPhotons T

in the parameters file. This sums the number of photon packets,
multiplied by their weight and divided by the total number of photon
packets and dumps them to "bins.dat". By running this procedure for
biasMagnitude = 1.d0 and then again with e.g. biasMagnitude = 100.d0 you
can check that you are reproducing the correct "spectrum" by comparing
the two output files. You should expect the non-ionizing part of the
spectrum to be much noisier than the ionizing part.

For those who use photoionAMR\_mod (i.e. domain decomposed models -
splitovermpi T) in the log file you will also be given the ratio of the
source luminosity to the sum of the energy per photon packet times its
weight near the start of every iteration. If everything is working
correctly, this should be close to 1.

For further information or if it not working properly, please contact
Tom Haworth (<haworth@astro.ex.ac.uk>)

## Periodic Boundary Conditions(domain decomposed models only)

In some cases you might want periodic boundary conditions. That is,
photons that leave the grid at one side, re-enter the grid at the
opposite side. An example of a case where this would be useful is to
provide better signal to noise for cells near the edge that are
otherwise not symmetrically sampled. To avoid infinite looping of low
energy photons, packets are only allowed to cross a periodic boundary
once. To include periodic boundary conditions, which are turned off by
default, simply include the following in your parameters file:

    periodicX T
    periodicY T
    periodicZ T

for the x, y and z boundaries respectively. Note that this only works
for domain decomposed photoionization models (splitovermpi = T).

## Customizing Atomic Species

You can specify what species you want present in a model, as well as
their relative abundances. At present you have to include Hydrogen, if
this is all that you want then include:

    hOnly T
    usemetals F

in the parameters file. To include just Hydrogen and Helium, you need
the following

    usemetals F

(hOnly is defaulted as False). Finally, to include metals as well simply
to nothing as they are included by default.

Default abundances of metals are set to those used in the Lexington
benchmark (relative to Hydrogen):

| Species | Default abundance (relative to Hydrogen) |
| :------ | ---------------------------------------: |
| H       |                                      1\. |
| He      |                                      0.1 |
| C       |                                   22.e-5 |
| N       |                                    4.e-5 |
| O       |                                   33.e-5 |
| Ne      |                                    5.e-5 |
| S       |                                   0.9e-5 |

To customize these abundances, modify the above figures using the
following names in your parameters file:

    h_abund
    he_abund
    c_abund
    n_abund
    o_abund
    ne_abund
    s_abund

## Retrieving data from .grid files

.grid files from domain decomposed photoionization/radiation
hydrodynamics models can be used to dump vtk/vtu files by including

    justdump T

in the parameters file. When executed the grid will be read in and
immediately dump a vtk/vtu file for that grid, upon completion of the
dump torus will abort.

\-- Main.ThomasHaworth - 05 Apr 2011

Note: doing domain decomposed photoionisation calculations will not not
work if torus has been compiled with the openmp=yes flag
