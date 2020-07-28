# Getting the Torus code

The Torus code is managed using [git](https://git-scm.com/). To
download the latest version of the code from the repository type:

`git clone https://<username>@bitbucket.org/tjharries/torus.git`

where `<username>` is your bitbucket.org username. You will also need to download the TORUS data files, which are in a different repository:

`git clone https://<username>@bitbucket.org/tjharries/torusdata.git`

You will need to tell TORUS where to find its data by setting the TORUS_DATA environment variable. For example if the Torus data directory is `/home/me/myTorusStuff/torusdata` then run
`export TORUS_DATA=/home/me/myTorusStuff/torusdata`
or
`setenv TORUS_DATA /home/me/myTorusStuff/torusdata`
depending on your shell.

If you prefer to use a stable version of Torus (rather than the latest version) then you need to check out Torus and switch to the required version e.g.
```
git clone https://<username>@bitbucket.org/tjharries/torus.git
cd torus
git checkout v4.0.1
```

# Building Torus

Torus can be built using the supplied build script (see method 1 below) which should make building Torus easier, particularly if you are not familiar with make files. You can also use the make file directly if you prefer (see method 2 below)

## Method 1: Using the build script

The build script will make an educated guess at how to build
Torus using either the Intel (`ifort`) or GNU (`gfortran`) Fortran
compilers (you will need at least one of these two compilers to be available). 
The build script should be run from the top level directory of the repository, 
for example to check out and build Torus version 4.0.1 run the following commands: 
```
git clone https://<username>@bitbucket.org:tjharries/torus.git
cd torus
git checkout v4.0.1
./buildtorus
```
This will create an executable file called `torus.openmp` which can be found in the `bin` directory. 

By default the script will build an executable compiled with OpenMP which enables Torus to run in parallel using cores which share memory (e.g. on a server, laptop or one node of a cluster). The script can take an argument which describes the type of parallelism to use (`openmp`, `mpi`, `hybrid` (MPI
and OpenMP), `single` (no parallelism), `all` (build multiple
executables all types of parallelism)). For example to build Torus using
MPI parallelism run the command
```
./buildtorus mpi
```
In this case the executable will appear in the bin directory in the top level of the repository with the name `torus.mpi`. 

If the executable has built successfully then you can proceed to the "Testing your build" section. 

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
| ifort     | The Intel compiler                                |

The this table describes the currently supported SYSTEM types relating
to specific machines:

| SYSTEM      | Description| 
| :---------- | :-------------------------------------------------:    |  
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

# Troubleshooting: FITS library

Torus needs access to the [cfitsio library](http://heasarc.gsfc.nasa.gov/docs/software/fitsio/fitsio.html) in order to write images and data cubes to FITS files. If you are building Torus on a Mac you can use [Homebrew](https://brew.sh) to install the cfitsio library (`brew install cfitsio`) and it will be found by the Torus install script. If the build script cannot find a cfitsio library then it will try to download and build one for you.

When using the make file directly different SYSTEMs will make different assumptions about where the FITS
library is located. Typically the make file will look in either your
home directory `(/home/username/cfitsio/lib)` or a standard location
such as `/usr/local/lib` or `/usr/lib`. If you know where the FITS library is located, but it is not being found, try setting the `LIBRARY_PATH` environment variable to the directory which contains `libcfitsio.a`. If need to build your own FITS library you can use `buildcfitsio.sh` from the scripts directory. 

Newer versions of the cfitsio library require a `-lcurl` flag to be included in the link command. This should be handled automatically by the build script but may need to be added to the make command if you are using the make file directly e.g. `make curlflag=yes`.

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