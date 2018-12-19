# SPH-Torus

SPH-Torus is a combination of Torus with Matthew Bate's SPH-NG code (see the [benchmarking and methods paper](http://ukads.nottingham.ac.uk/abs/2010MNRAS.403.1143A) which applied the code to modelling a circumstellar disc.)

There is a script called `build_sphtorus.sh` in the `scripts` directory
which combines Torus and SPH-NG in a single executable (called
`sphtorus`). To use the script check out copies of the Torus and SPH-NG
source code into the same directory and run the build script from this
directory. You will need to uncomment the call to `montecarloRT` in
`derivi_P_gradh_MPI.F`

The build script can take flags e.g. to control parallelisation options.
For example to build an MPI enabled `sphtorus` executable run

`./torus/scripts/build_sphtorus.sh -mpi`

To see a full list of options run

`./torus/scripts/build_sphtorus.sh -h`