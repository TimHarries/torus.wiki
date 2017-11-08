%META:TOPICINFO{author="DavidAcreman" date="1449680793" format="1.1"
version="1.4"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Timings for OpenMP version of Torus: Summer 2013 results

2D disc benchmark running on Zen using gfortran 4.6.3 and Torus r4065.
The timings are for an average Lucy iteration.

| **Number of threads** | **Time** | **Speed-up** | **Efficiency**
|

|           |        |    |    |  |   |        |      |      |  |   |       |      |      |  |   |       |      |      |  |    |       |      |      |  |    |       |      |      |
| --------- | ------ | -- | -- |  | - | ------ | ---- | ---- |  | - | ----- | ---- | ---- |  | - | ----- | ---- | ---- |  | -- | ----- | ---- | ---- |  | -- | ----- | ---- | ---- |
| No OpenMP | 199.2s | \- | \- |  | 2 | 106.1s | 1.88 | 0.94 |  | 4 | 54.3s | 3.67 | 0.92 |  | 6 | 37.3s | 5.34 | 0.89 |  | 12 | 20.6s | 9.67 | 0.81 |  | 24 | 13.4s | 14.9 | 0.62 |

2D disc benchmark running on Zen using ifort 12.1 and Torus r4065. The
timings are for an average Lucy iteration.

| **Number of threads** | **Time** | **Speed-up** | **Efficiency**
|

|           |        |    |    |  |   |        |      |      |  |   |       |      |      |  |   |       |      |      |  |    |       |      |      |  |    |       |      |      |
| --------- | ------ | -- | -- |  | - | ------ | ---- | ---- |  | - | ----- | ---- | ---- |  | - | ----- | ---- | ---- |  | -- | ----- | ---- | ---- |  | -- | ----- | ---- | ---- |
| No OpenMP | 191.2s | \- | \- |  | 2 | 181.4s | 1.05 | 0.52 |  | 4 | 93.4s | 2.05 | 0.51 |  | 6 | 63.8s | 3.00 | 0.50 |  | 12 | 33.9s | 5.64 | 0.47 |  | 24 | 20.4s | 9.37 | 0.39 |

This suggests that the poor scaling seen previously only happens with
ifort, and gfortran seems to scale fine.

## Timings for OpenMP version of Torus: older results

2D disc benchmark running on Zen using ifort 11. Both OpenMP and serial
build used **`-O3 -xT`** flags. The timings are for a typical Lucy
iteration; the OpenMP runs took 9 iterations and the serial run took 12
iterations.

| **Number of threads** | **Time** | **Speed-up** | **Efficiency** | |
No OpenMP | 211s | - | - | | 1 | 281s | - | - | | 2 | 194s | 1.09 | 0.54
| | 4 | 129s | 1.64 | 0.41 | | 8 | 89s | 2.37 | 0.30 |

Speed-up is time on 1 processor divided by time on N processors (I've
used the non-OpenMP case for the single thread run time). Efficiency is
speed-up divided by number of processors.

Here are timings for the HII region benchmark. As all runs take 12
iterations the time is for the whole run.

| **Number of threads** | **Time** | **Speed-up** | **Efficiency** | |
No OpenMP | 51m 27s | - | - | | 1 | 54m 43s | - | - | | 2 | 29m 49s |
1.73 | 0.86 | | 4 | 15m 59s | 3.22 | 0.80 | | 8 | 8m 48s | 5.85 | 0.73 |

### Notes

ifort generates an internal error if there is a type conversion in a
statement which is declared atomic.

If Torus is built with gfortran using OpenMP and an optimisation flag
then the resulting executable produces a seg fault or bus error. Adding
**`-g`** or removing specification of the optimisation level makes the
problem go away.

This is with default pinning i.e. KMP\_AFFINITY was not set.

Torus built with gfortran and OpenMP will now run the 2D disc and HII
region benchmarks in about 32 minutes on 4 threads (no debug flags, no
optimisation flags). This is a significant improvement over the
performance during the version 1.3 tests.

\-- Main.DavidAcreman - 15 Sep 2010
