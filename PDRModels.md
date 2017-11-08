%META:TOPICINFO{author="ThomasHaworth" date="1450095387" format="1.1"
reprev="1.3" version="1.3"}% %META:TOPICPARENT{name="TorusUserManual"}%

# TORUS-3DPDR

Torus is coupled with 3D-PDR (Bisbas et al. 2012, MNRAS, 427, 2100) code
to model the chemistry of photodissociation regions (pdr's). This work
has been done by Thomas Haworth (Cambridge/Exeter) and Thomas Bisbas
(UCL). The details and testing of the coupled code are given in Bisbas
et al. (2015), MNRAS, 454, 2828. The svn branch for torus\_3dpdr is in
.../branches/torus\_3dpdr. Note that the svn version is not yet fully up
to date, but this is being worked on...

TORUS-3DPDR highlights/summary

\* Calculate the UV field everywhere on the grid using domain decomposed
Monte Carlo photoionisation (photoionAMR\_mod.F90). Gives temperature in
ionised gas \* UV field is fed into the PDR modules \* PDR modules use
the UV field to work out abundances and level populations of various
species, as well as calculate the gas and dust temperature. \* Result is
more accurate thermal properties (i.e. not going from fully ionised,
10^4K, to molecular 10K across only ~1 cell) as well as the means to
produce powerful synthetic observations (the normal torus molecular
calculations assume an abundance - I've not yet done a full comparison
to figure out in what regime torus-3dpdr becomes essential). \* Can
combine PDR with normal torus radiation hydrodynamics (this is done in a
very simple 1D case in Haworth et al. 2015, but Haworth intends to
pursue this area of research in the near future.)

Main parameters for the input deck are

    pdr T
    hlevel <integer> 
    UV_low <double>
    UV_high <double>

where hlevel determines the number of healpix rays (12\*4\*\*hlevel
rays) and UV\_low/UV\_high specify the lower and upper frequencies that
are considered "UV" by the PDR calculation.

If you want to prescribe a UV field rather than calculate it directly
you need to specify the %uv\_vector in the geometry specification in
amr\_mod. For example, to set up a 10 draine UV field impinging from the
-x direction you would specify

``` 
    thisOctal%uvvector(subcell)%x = 10.*Draine/1.d10
    thisOctal%uvvector(subcell)%y = 0.d0
    thisOctal%uvvector(subcell)%z = 0.d0
```

The latter involves running a photoionization calculation that tracks
the vectors of the UV field. I.e. use all the usual photoionization
parameters plus

    UV_vector T

You can then either read in the result and do the pdr stuff in a new
calculation or call the pdr routines as part of the same single
calculation ( pdr T, photoioneq T...).

I'll add comments on doing radiation hydro with the PDR, as well as some
tests to /torus/benchmarks shortly...

\-- Main.ThomasHaworth - 25 Oct 2013
