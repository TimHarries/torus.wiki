%META:TOPICINFO{author="DavidAcreman" date="1283421442" format="1.1"
reprev="1.5" version="1.5"}%
%META:TOPICPARENT{name="TorusStableVersions"}%

# Torus Version 2.0

The gfortran tests were not run for version 2.0 as they are very slow.
It looks like gfortran has problems with the CRITICAL sections in
toNextEventAMR (and similar).

## Test results

### Benchmark results

| **System** | **HII\_region** | **disc** | **disc\_cylindrical** |
**hydro** | **molebench** | | zen debug no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | |
zen debug yes | \<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | | ompi debug no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\>\* | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | |
ompi debug yes | \<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="red"\>Fail\</font\>\*\* |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | | g95 debug no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | Not
run | Not run | \<font color="green"\>Pass\</font\> | | g95 debug yes |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | Not run | Not run | \<font
color="green"\>Pass\</font\> |

\* Some panics when traversing grid.

\*\* Failed when writing tau to VTK file because lambdaSmooth was not
set. Fixed in the tagged version.

### Benchmark timings

| **System** | **HII\_region** | **disc** | **disc\_cylindrical** |
**hydro** | **molebench** | | zen debug no | 7m 10s | 12m 13s | 122m 46s
| 39s | 40s | | zen debug yes | 39m 39s | 33m 31s | 339m 45s | 50s | 4m
52s | | ompi debug no | 27m 56s | 28m 26s | 325m 59s | 11s | 5m 10s | |
ompi debug yes | 73m 41s | 69m 38s | - | 27s | 149m 35s | | g95 debug no
| 111m 42s | 100m 12s | - | - | 6m 10s | | g95 debug yes | 283m 17s |
249m 21s | - | - | 16m 50s |

\-- Main.DavidAcreman - 06 Apr 2010
