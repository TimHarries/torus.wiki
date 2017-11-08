%META:TOPICINFO{author="BenAmberySmith" date="1401801533" format="1.1"
reprev="1.6" version="1.6"}% %META:TOPICPARENT{name="TorusUserManual"}%
TORUS is a radiation transfer and radiation-hydrodynamics code developed
by Tim Harries and co-workers. Originally developed at St. Andrews and
UCL the code developers are now primarily based at the University of
Exeter in the sunny southwest of the UK near the English
Riviera\<sup\>1\</sup\>.

The basic philosophy of TORUS is one of flexibility. The code has a
basic infrastructure that includes the AMR mesh scheme (first developed
by Neil Symington) that is used by several physics modules including
atomic line transfer in a moving medium (developed by Tim Harries,
Ryuichi Kurosawa and Neil Symington), molecular line transfer (Dave
Rundle and Tim Harries), photoionization (Tim Harries), radiation
hydrodynamics (Tim Harries, Dave Acreman, Tom Haworth) and radiative
equilibrium (Tim Harries, Dave Acreman, Ryuichi Kurosawa). The code has
been used to tackle a wide variety of problems from magnetospheric
accretion onto T Tauri stars, spiral nebulae around Wolf-Rayet stars,
discs around Herbig AeBe stars, structured winds of O supergiants and
Raman-scattered line formation in symbiotic binaries, and dust emission
and molecular line formation in star forming clusters.

As of today (3rd June 2014) the code consists of approximately 180000
lines of Fortran 2003. The code itself is written to fairly tight coding
guidelines, and should be fairly readable - although it is admittedly
sparsely commented we use self-explanatory variable and subroutine names
as much as possible. The code also makes extensive use of fortran
modules, and is compiled using a standard Gnu makefile. The code is
parallelized using both MPI and OMP, and can uses these parallel
sections either separately or in a hybrid mode. Most physics modules
have quite low communication overhead.

TORUS has been compiled on a wide variety of system architectures. We
regularly run the code at Exeter using **`ifort`** and compile the code
nightly using **`gfortran`** and **`nagfor`**. A nightly test suite
(developed by Dave A) is run from the subversion repository ensuring
that the current repository version at least compiles and runs basic
benchmarks for radiative equilibrium, molecular statistical equilibrium
and hydrodynamics (a Sod shock tube test).

We rely very little on external libraries. If you want to have your
output files as FITS (which we recommend) then you need to have the
cfitsio library installed and in your linking path when compiling. You
need MPI libraries (we use the intel one or openMPI here) if you want to
use the MPI parallelization, and you need an OMP-directive compatible
fortran compiler to access the OMP or hybrid modes. Visualization of the
torus models can be achieved via any suitable 3rd party program that can
read the VTK format files that TORUS produces (we prefer visit here, but
paraview can be good too).

If you are reading this then you have been given access to TORUS -
please respect our intellectual property and do not distribute the code.
We are of course really happy for groups to use the code and are excited
to see results from it appearing in the refereed literature.

Finally the TORUS code is the result of the intellectual effort of a
small group of dedicated astronomers, most of whom are at a fairly early
career stage. It is therefore extremely important that they get credit
for their hard work\!

Tim Harries

6th January 2011

\<sup\>1\</sup\> *May I ask what you expected to see out of a Torquay
hotel bedroom window? Sydney Opera House, perhaps? The Hanging Gardens
of Babylon? Herds of wildebeest sweeping majestically...?* Basil Fawlty

\-- Main.DavidAcreman - 13 Feb 2009

%META:FILEATTACHMENT{name="protostar.tif" attachment="protostar.tif"
attr="" comment="AMR mesh showing accretion onto a T Tauri star"
date="1294397189" path="protostar.tif" size="2475062"
stream="protostar.tif" user="Main.TimHarries" version="1"}%
