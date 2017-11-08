%META:TOPICINFO{author="DavidAcreman" date="1282905417" format="1.1"
reprev="1.6" version="1.6"}%
%META:TOPICPARENT{name="TorusStableVersions"}%

# Torus Stable version 1.3

Version 1.3 is the last Torus version 1.x. The CVS tag is v1-3.

## Test results

### Benchmark results

| **System** | **debug** | **HII\_region** | **disc** |
**disc\_cylindrical** | **hydro** | **molebench** | | zen | no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | |
zen | yes | \<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | | ompi | no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | |
ompi | yes | \<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> |
\<font color="green"\>Pass\</font\> | \<font
color="red"\>Fail\</font\>**\*** | | g95 | no | \<font
color="green"\>Pass\</font\> | \<font color="green"\>Pass\</font\> | Not
run | Not run | \<font color="green"\>Pass\</font\> | | g95 | yes |
\<font color="green"\>Pass\</font\> | \<font
color="green"\>Pass\</font\> | Not run | Not run | \<font
color="green"\>Pass\</font\> | | gfortran | no | \<font
color="green"\>Pass\</font\> | \<font color="red"\>Fail\</font\>\*\* |
Not run | Not run | \<font color="green"\>Pass\</font\> | | gfortran |
yes | \<font color="red"\>Fail\</font\>\* | \<font
color="green"\>Pass\</font\> | Not run | Not run | \<font
color="green"\>Pass\</font\> |

\* This failure was due to the parameters file not having a newline at
the end of the file. The line number count was off by one and an out of
bounds array access caused Torus to crash out. The fix is to increase
the size of the cLines array by one, so that if the final newline
character is missing the array is still large enough.

\*\* The timing for gfortran with OpenMP and -O3 is slower than the
debug version - there's clearly something wrong here. This will be added
to the list of known problems but I won't try and fix it for version
1.3.

**\*** Here's the failure:

    [getafix:70558] *** Process received signal ***
    [getafix:70558] Signal: Floating point exception (8)
    [getafix:70558] Signal code: Floating point divide-by-zero (1)
    [getafix:70558] Failing at address: 0x6399e
    [ 1] (utils_mod_MP_lured:F(0,1) + 0x371) [0xbff8a6c8, 0x0006399e] 
    [ 2] (utils_mod_MP_luslv:F(0,1) + 0xf7) [0xbff8a748, 0x000635c6] 
    [ 3] (molecular_mod_MP_solvelevels:F(0,1) + 0x3bb9) [0xbff8b328, 0x007bdb8e] 
    [ 4] (molecular_mod_MP_molecularloop:F(0,1) + 0x68a6) [0xbff91458, 0x007a69ad] 
    [ 5] (MAIN_:F(0,1)=r(0,1);-2147483648;2147483647; + 0x5a1d) [0xbfffc5e8, 0x009763c5] 
    [ 6] (main + 0x24) [0xbfffc608, 0x009d57e4] 
    [ 7] (_start + 0xd0) [0xbfffc648, 0x00001c09] 
    [ 8] (start + 0x28) [0xbfffc664, 0x00001b38] 
    [ 9] [0x00000000, 0x00000001] (FP-)
    [getafix:70558] *** End of error message ***
    mpirun noticed that job rank 0 with PID 70555 on node getafix.astro.ex.ac.uk exited on signal 15 (Terminated). 
    3 additional processes aborted (not shown)

I've run molebench 5 times without this problem so I suspect it is
intermittent occurrence with an element of the array passed to luslv
ending up as zero (could be an underflow).

### Benchmark timings

| **System** | **debug** | **HII\_region** | **disc** |
**disc\_cylindrical** | **hydro** | **molebench**
|

|          |     |          |                   |                   |     |         |  |          |     |          |                  |                    |     |        |  |      |    |         |                  |                   |     |         |  |      |     |         |                  |                    |     |    |  |     |    |        |                   |    |    |       |
| -------- | --- | -------- | ----------------- | ----------------- | --- | ------- |  | -------- | --- | -------- | ---------------- | ------------------ | --- | ------ |  | ---- | -- | ------- | ---------------- | ----------------- | --- | ------- |  | ---- | --- | ------- | ---------------- | ------------------ | --- | -- |  | --- | -- | ------ | ----------------- | -- | -- | ----- |
| zen      | no  | 5m 32s   | 10m 11s (10 lucy) | 99m 59s (10 lucy) | 36s | 55s     |  | zen      | yes | 30m 19s  | 22m 28s (9 lucy) | 264m 50s (10 lucy) | 49s | 6m 16s |  | ompi | no | 22m 33s | 21m 15s (9 lucy) | 273m 8s (10 lucy) | 11s | 13m 16s |  | ompi | yes | 57m 26s | 51m 31s (9 lucy) | 580m 56s (10 lucy) | 27s | \- |  | g95 | no | 88m 1s | 89m 38s (11 lucy) | \- | \- | 6m 7s |
| g95      | yes | 218m 51s | 179m 8s (9 lucy)  | \-                | \-  | 16m 15s |  | gfortran | no  | 317 m 7s | 247 min 20s      | \-                 | \-  | 1m 51s |
| gfortran | yes | \-       | 207m 2s (9 lucy)  | \-                | \-  | 15m 42s |

Molebench timings vary a lot because the maximum number of rays used
varies. The disc benchmarks show less variation in the number of Lucy
iterations required so are more easily comparable in the above table.

### Compilers

Tests on Zen use Intel fortran compiler version 11.1

The g95 and ompi systems use g95 stable version 0.92

gfortran is from GCC version 4.4.3 and uses OpenMP.

\-- Main.DavidAcreman - 18 Aug 2010
