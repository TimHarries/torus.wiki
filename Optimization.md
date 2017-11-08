%META:TOPICINFO{author="ThomasHaworth" date="1301496650" format="1.1"
reprev="1.4" version="1.4"}%
%META:TOPICPARENT{name="RadiationHydrodynamicsModels"}%

# Optimization

This page outlines our work in optimizing TORUS. It is born in parallel
to quite a lot of work on this, so will be quite rough and ready and
will contain a lot of raw results.

## 1\. Photon Packet Bundling

I have been working on improving the speed of the domain decomposed
photoionization routine. One way of doing this is to send photon packets
between ranks in bundles rather than one at a time, thus cutting
computational cost due to communications. Here I will include a
temporary section detailing my findings and some of the details of the
procedure. At present, touch wood, it seems to be working rather well...

### 1.1 Method

The basic idea here is to reduce our computation time by limiting the
number of communications between threads that have to take place. They
are to send bundles of photons to one another rather than sending them
one at a time. To achieve this there have been quite a few additions to
photoionAMR\_mod.F90. Here I will detail a few of the new components and
give a rough recipe for the bundling algorithm.

#### 1.1.1 Photon Packets And Their Stacks

A custom data type "photonpacket" has been added which contains all of
the information about a single photon packet (position, direction,
frequency, time allowed for propagation, weight, destination). By using
an array you can store a number of these photonpackets using one
variable name. It also means that the sending of an entire stack of
photon packets can be handled by a single MPI\_SEND.

In order to be able to send custom data types using MPI the data type
has to be defined and committed beforehand, this is quite a complex
process so I will not detail it here just now. If you need assistance
with this then feel free to contact me.

#### 1.1.2 The recipe

### 1.2 Results

#### 1.2.1 Lexington Benchmark

My first test was a simple check of the Lexington benchmark (mainly to
check that the code was still actually working). I find the solution is
unchanged between my previous version of the code and the bundling
version. I note that this was quite a low-resolution version that I ran,
the nightly test-suite uses 256 cells whereas here I only use 128. I
will run a 256 version very shortly to provide more meaningful times and
results (to encourage the belief that the code still works).

  - Below is the temperature structure for the Lexington benchmark as
    calculated by TORUS both before and after bundling. Their agreement
    is good so it looks like everything still works. Note that this is
    for 256 cells: \<br /\> \<img src="%ATTACHURLPATH%/LexBunTest.jpg"
    alt="LexBunTest.jpg" width='720' height='504' /\>

Despite not expecting any improvement in performance in 1D scenarios,
there was still a definite minor improvement at this stage **Note the
times below are from an old run using 128 cells, they do not correspond
to the results above (I haven't checked them yet)**:

|Stack size (zeroth rank/other ranks)|N Processors | Time for iteration
| |Old Model| 5 | 7:13.1016 | |100/100| 5 | 6:52.7266 |

#### 1.2.2 Radiatively driven implosion of a Bonnor-Ebert sphere

This test should provide the most "room for improvement", or noticeable
change. The details of the model are/will be outlined in section 4 of
this page. It is three dimensional and, since the source is off the
grid, will rapidly involve the use of numerous threads.

My first test was simply for a single iteration of 4194304 photon
packets (iteration 6) on a 64x64x64 cells grid.

|Stack size (zeroth rank/other ranks)|N Processors | Time for iteration
| |Old Model| 9 | 1:10.9844| |100/100| 9 | 54.6953 | |200/200| 9 |
53.1875 | |500/500| 9 | 53.9375 | |100/1000| 9 | 1:12.2188 | |300/300| 9
| 53.4609 |

|Stack size (zeroth rank/other ranks)|N Processors | Time for iteration
| |Old Model| 65 | 48.6562| |200/200| 65 | 18.0547 |

Here are the times, using standard queue, for an iteration from the BES
model running 268435456 (~270million) photon packets. This is big:
|Stack size (zeroth rank/other ranks)|N Processors | Time for iteration
| |Old Model| 65 | 149:16.6875| |200/200| 65 | 123:35.9688 |

So a reduction in time of about 25 minutes. I think that it is possible
that an iteration of this size will run faster with larger stack sizes.

It is important to remember that the optimum bundle size will probably
be a function of the total number of photon packets to propagate and
dimensionality. I am looking to make the bundle sizes automatically vary
with each iteration.

#### 1.2.3 hii\_test

I mentioned above the the RDI-BES model is probably going to the one
that demonstrates the best improvement in computation timescales. I am
also checking the performance of the hii\_test, detailed in the
[Benchmark Tests](BenchmarkTesting) section. This model has the zeroth
rank passing to one other rank only, since the source is in a corner.

This will come soon, I have been running an hii\_test with the new
scheme, but using the mpiexpress queue. It would therefore be misleading
to compare this with my other std queue
job

|                                      |              |                    |  |           |  |  |
| ------------------------------------ | ------------ | ------------------ |  | --------- |  |  |
| Stack size (zeroth rank/other ranks) | N Processors | Time for iteration |  | Old Model |  |  |

### 1.3 Does the optimal stack size vary with nMonte?

## 2\. Hybrid - OpenMP and MPI

I have modified the bundling photoionization routine outlined above to
use both openMP and MPI. Previously for e.g. a three dimensional model,
the domain could be split into 8 or 64 smaller cubes which are handled
by individual processors with one governor rank (i.e. 9 or 65 threads in
total) and communicate using MPI. Now, each of these MPI threads runs on
an entire node of processors (thus requiring 9 or 65 nodes) with the
excess processes on each node being used to parallelise certain parts of
the code with openMP.

Specifically, the photon packet stack is received as usual, only now
each sub-domain can propagate 8 photon packets at a time instead of just
one.

I am currently running the first speed checks and ironing out the
occasional bugs as they are found.

Accuracy and speed results shortly

\-- Main.ThomasHaworth - 09 Feb 2011

%META:FILEATTACHMENT{name="LexBunTest.jpg" attachment="LexBunTest.jpg"
attr="" comment="" date="1297270471" path="LexBunTest.jpg" size="22632"
stream="LexBunTest.jpg" user="Main.ThomasHaworth" version="1"}%
