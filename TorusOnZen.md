%META:TOPICINFO{author="DavidAcreman" date="1447845319" format="1.1"
reprev="1.1" version="1.1"}% %META:TOPICPARENT{name="WebHome"}%

# Building and running Torus on Zen

## Building Torus using the Makefile

There are two SYSTEMs in the Torus Makefile for use on Zen. If you want
an MPI build then use the `zen` SYSTEM e.g.

**`make SYSTEM=zen`**

If you want an OpenMP build then use the `zensingle` SYSTEM e.g.

**`make SYSTEM=zensingle openmp=yes`**

These configurations use the Intel compiler which is available by
default on zen.

## Building Torus using the build script

Alternatively you can use the build script which is set up to build
torus on a number of platforms, including Zen. For example to check out
and build an openmp configuration:

**`svn co !https://repository.astro.ex.ac.uk/torus/trunk/torus`** \<br\>
**`./torus/scripts/buildtorus.sh openmp`**

You can replace openmp with mpi, hybrid (OpenMP and MPI) or single (no
parallelism). Run the script with the `-h` option to see the help
message.

## Running Torus

By default Torus on Zen will build with support for the netCDF file
format. If you add

**`module load netcdf4`**

to your `.cshrc` file this will make sure that the netCDF library can be
found when Torus runs.

\-- Main.DavidAcreman - 18 Nov 2015
