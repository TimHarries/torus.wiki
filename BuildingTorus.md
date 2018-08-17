# Getting the Torus code

The Torus code is managed using [git](https://git-scm.com/). To
download the latest version of the code from the repository type:

`git clone https://<username>@bitbucket.org:tjharries/torus.git`

where `<username>` is your bitbucket.org username. You will also need the TORUS data files which are in a different repository:

`git clone https://<username>@bitbucket.org:tjharries/torusdata.git`

If you prefer to use a stable version of Torus (rather than the latest version) then you need to check out Torus and switch to the required version e.g.
```
git clone git@bitbucket.org:tjharries/torus.git
cd torus
git checkout v4.0
```

# Building Torus

Torus can be built using the supplied build script (see method 1 below) which should make building Torus easier, particularly if you are not familiar with make files. You can also use the make file directly if you prefer (see method 2 below)

## Method 1: Using the build script

The build script will make an educated guess at how to build
Torus using either the Intel (`ifort`) or GNU (`gfortran`) Fortran
compilers (you will need one of these two compilers to be available). 
The build script should be run from the top level directory of the repository, 
for example to check out and build Torus version 4.0 run the following commands: 
```
git clone https://<username>@bitbucket.org:tjharries/torus.git
cd torus
git checkout v4.0
./buildtorus
```
This will create an executable file called `torus.openmp` which can be found in the `bin` directory. 

By default the script will build an executable compiled with OpenMP which enables Torus to run in parallel using cores which share memory (e.g. on a server, laptop or one node of a cluster). The script can an argument which describes the type of parallelism to use (`openmp`, `mpi`, `hybrid` (MPI
and OpenMP), `single` (no parallelism), `all` (build multiple
executables all types of parallelism)). For example to build Torus using
MPI parallelism run the command
```
./buildtorus mpi
```
In this case the executable will appear in the bin directory in the top level of the repository with the name `torus.mpi`. 

The default is to build with support for FITS files so you will need to
have a FITS library available. If the build is having trouble
finding the FITS library see below for more details of how to install the FITS
library.

## Method 2: Using the Makefile

The Torus repository contains a Makefile which can be used to build the
code for a number of different systems. There are generic systems, which
can be used to build Torus for a particular compiler, and more
specialised systems which are used to build Torus on a particular
machine (typically an HPC system). System specific options (e.g.
compiler flags) are specified in the Makefile so you should not need to
set these up, unless you are using a new compiler or you want to tailor
the build for your specific machine.

Torus is known to build using the freely available
[gfortran](http://gcc.gnu.org/fortran/) compiler and the commercial
[Intel Fortran
compiler](http://software.intel.com/en-us/articles/intel-fortran-compiler-professional-edition-for-linux-documentation/).
These compilers are routinely used to run Torus so you can expect them
to run typical configurations successfully. 

The environment variable `SYSTEM` is used to tell the Makefile which
configuration to use. For example to use the `gfortran` configuration
(suitable for the gfortran compiler on Mac OS X and Linux) in csh type

`setenv SYSTEM gfortran`

in bash type

`export SYSTEM=gfortran`

Alternatively you can set this environment variable in your `.cshrc` or
`.bashrc` file.

The this table describes the supported SYSTEM types which provide
generic configurations for particular compilers:

| SYSTEM    | Description                                       |
| :-------- | :-----------------------------------------------: |
| gfortran  | The GNU gfortran compiler (gcc.gnu.org/fortran)   |
| ifort     | The intel compiler                                |

The this table describes the currently supported SYSTEM types relating
to specific machines:

| SYSTEM      | Description| 
| :---------- | :-------------------------------------------------:    | 
| complexity  | The Leicester Dirac system AKA complexity cluster      |  
| isca        | Intel MPI compiler on the Exeter University HPC system |

You can now go into the torus directory and build the code
```
    cd torus
    make depends
    make
```
Several options can be passed to the make process. Firstly there are
options controlling the parallelisation:

| Option |        Description            |      Default      |
| :----- | :------------------------:    | :---------------: |
| mpi    | Build with MPI parallelism    | Depends on SYSTEM |
| openmp | Build with OpenMP parallelism | No                |

The following options include or exclude major functionality from Torus.
Excluding parts of the code will reduce compile time and may reduce
memory use (e.g. Building without the photoion or sph options excludes
some statically allocated octal components.

| Option   |       Description       | Default  |
| :------- | :---------------------: | :------: |
| hydro    | Include hydrodynamics   |     yes  |
| photoion | Include photoionisation |     yes  |
| atomic   | Include atomic physics  |     yes  |

These options govern linking to external
libraries:

| Option  |                       Description                        | Default  |
| :------ | :------------------------------------------------------: | :------: |
| cfitsio |               Link with cfitsio libraries                |     yes  |
| hdf     | Build with hdf5 support required for reading flash dumps |      no  |

These options are useful when developing code:

| Option  |        Description        | Default |        Notes         |
| :------ | :-----------------------: | ------: | :------------------: |
| debug   | Switch on debugging flags |      no |                      |
| profile |     Enable profiling      |      no |                      |
| trace   | Use Intel trace collector |      no | Intel compilers only |

For example to build torus without linking to the cfitsio libraries and
with debug flags enabled use
```
    make cfitsio=no debug=yes
```
You may need to remove all files from a previous build and start from
scratch (for example if you have previously compiled with debug flags
and need to recompile without debug flags). The Makefile has an option
to clean up files from the previous build `make clean`

## FITS library

By default Torus will try to link with the [FITS
library](http://heasarc.gsfc.nasa.gov/docs/software/fitsio/fitsio.html).
Different SYSTEMs make different assumptions about where the FITS
library is located, but typically the build will look in either your
home directory (`/home/username/cfitsio/lib)` or a default location
(e.g. `/usr/local/lib` or `/usr/lib`).

If you know where the FITS library is, but the Torus build is not
finding it, try setting the `LIBRARY_PATH` environment variable to the
directory which contains `libcfitsio.a`.

If you can't find a `libcfitsio.a` file then you can build your own as
follows:

1.  Download the source code: `ftp`
    `ftp://heasarc.gsfc.nasa.gov/software/fitsio/c/cfitsio_latest.tar.gz`
2.  Unpack the source code: `tar zxvf cfitsio_latest.tar.gz`
3.  Move into the directory which contains the cfitsio source code: `cd
    cfitsio`
4.  Configure the build: `./configure --prefix=${HOME}/cfitsio`. On a
    Mac use `./configure --prefix=${HOME}/cfitsio CC=cc`
5.  Build the library: `make`
6.  Install the library: `make install`

Newer versions of the cfitsio library require a -lcurl flag at link time. If your build fails then try adding curlflag=yes to the buildtorus command: `./buildtorus curlflag=yes`.

# Testing your build

Assuming that you complete compilation without error messages, you can
check that your torus executable is doing the right thing using the
benchmark tests that torus runs on an nightly basis. 

If you have built the torus.openmp executable using the build script (as 
described above) then you can just type

`./runbench nbody`

This will run the nbody benchmark in a directory called "run". 

The parameter files and scripts to check the test results are located at

    /torus/benchmarks/

The tests themselves cover different aspects of the code including
hydrodynamics (/torus/benchmarks/hydro1d), photoionization(HII\_region,
HII\_regionMPI) and molecular line transport (molebench).