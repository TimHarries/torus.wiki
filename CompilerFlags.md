%META:TOPICINFO{author="DavidAcreman" date="1322650282" format="1.1"
version="1.7"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Compilers and compiler flags

gfortran is a freely available compiler which can be used to compile
Torus, including OpenMP if required. The Intel Fortran compiler (ifort)
is the compiler available on Zen (Exeter's HPC machine). The NAG
compiler (nagfor) is particularly useful for debugging but I'm not aware
of it being used for any Torus science runs. We previously used g95 to
build Torus, however gfortran seems to have overtaken g95 and g95 has
now been removed from the daily test.

There are some [compiler
comparisons](http://www.polyhedron.com/compare0html) (from the vendor
Polyhedron Software) which list
[debugging](http://www.polyhedron.com/pb05-linux-diagnose0html) and
[optimisation](http://www.polyhedron.com/pb05-linux-f90bench_p40html)
flags for different compilers.

## gfortran

See the
[documentation](http://gcc.gnu.org/onlinedocs/gcc-4.6.2/gfortran/Invoking-GNU-Fortran.html)
for more details on gfortran compiler flags.

#### Debug flags

| -fcheck=all | Enable run-time error checking (replaces -fbounds-check
from gfortran v4.5 onwards)| | -pedantic-errors -std=f2003 | Check for
compliance with F2003 standard. Needs -fall-intrinsics to allow
intrinsics in unix\_mod to be used | | -fbacktrace -g | Needed for
traceback from run-time crashes | | -ffpe-trap=invalid,zero,overflow|
Trap floating point exceptions| | -Wunderflow | Warn about underflows
with numerical constants | | -Wall | Enable a set of commonly used
warning flags | | -Werror | Turn warnings into errors |

In the list of compiler flags used by Polyhedron they also include `-W`
but this produces spurious warnings when used with -Wall, so it's not
included in the Torus build.

## ifort

#### Debug flags

| -g | Retain symbol table information | | -O0 | Explicitly disable
optimisations | | -warn | Enable all compile time warnings | |
-traceback | Stack trace from run-time failures | | -fpe0 | Floating
point exception trapping (but not underflow) | | -fp-stack-check | Check
floating point stack is in correct state | | -gen-interfaces | Generate
an F90 interface for subroutines where one is not otherwise used | |
-check all | Enable extensive run-time error checking |

Optimisation flags are currently only `-O3`. For details on how to use
`ifort` to target a specific processor see [this
guide](http://software.intel.com/en-us/articles/performance-tools-for-software-developers-intel-compiler-options-for-sse-generation-and-processor-specific-optimizations/)
on the Intel web site.

## nagfor

`nagfor` is used primarily for debugging and checking so debug flags are
listed but not optimisation
flags.

#### Debug flags

|         |                                             |  |            |                                             |  |        |                                    |  |                    |                                                                  |
| ------- | ------------------------------------------- |  | ---------- | ------------------------------------------- |  | ------ | ---------------------------------- |  | ------------------ | ---------------------------------------------------------------- |
| \-C=all | All run-time checks apart from -C=undefined |  | \-g -gline | Produce debugging and traceback information |  | \-info | Produce extra information messages |  | \-nocheck\_modtime | Required to suppress spurious warnings about out of date modules |

**`-C=undefined`** cannot be used at present as it does not allow use of
some intrinsic modules required by Torus and all parts of the code must
be compiled with this flag if it is in use.

## [g95](http://www.g95.org/)

Debug flags are listed for g95 but not optimisation flags. If you need
speed use gfortran rather than g95.

#### Debug flags

| -g3 | Keep symbol table information | | -fbounds-check | Check for out
of bounds array access | | -ftrace=full | Full traceback from run-time
errors| | -fimplicit-none | Do not allow implicit typing | | -freal=nan
| Initialise real variables to NaN | | -Wall | Enable most warning
messages | | -Wunused-internal-procs | Warn about unused internal
procedures (not included in -Wall)| | -Wno=140,141,112 | Suppress these
warnings | | -Werror | Change warnings into errors | |
-Wunused-parameter | Warn about unused parameters (not used with MPI,
not included in -Wall) |

Run-time floating point exception trapping is enabled using environment
variables. In the daily test the following are set:
**`G95_FPU_INVALID=true G95_FPU_ZERODIV=true G95_FPU_OVERFLOW=true`**

F2003 checking (`-std=f2003`) is not enabled as `sizeOf` is not
recognised even with `-fintrinsic-extensions`.

\-- Main.DavidAcreman - 11 Jan 2011
