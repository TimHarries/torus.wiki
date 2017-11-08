%META:TOPICINFO{author="ThomasHaworth" date="1297335372" format="1.1"
reprev="1.13" version="1.13"}%
%META:TOPICPARENT{name="RadiationHydrodynamicsModels"}%

# Benchmark Tests

The stand alone hydrodynamics of torus needs to be tested before being
used in conjunction with radiative transfer to study new problems.
Updates on progress (success and failure) will be detailed here.
Currently aiming to achieve working results for the benchmarks detailed
below in version 2 of torus.

### 2.1. The Sod Shock Tube Test

The Sod shock tube test begins with two equal sized systems, containing
an ideal gas, separated by a partition. The starting density, and hence
pressure, in one partition is greater than the other. At time "t" = 0,
the partition is removed and the system allowed to evolve. The
analytical density solution in one dimension was found by Gary A. Sod in
1978, acceptable agreement with this analytical solution consitutes a
pass for torus.

  - Below is a schematic of the initial setup of the Sod shock tube:
    \<br /\> \<img src="%ATTACHURLPATH%/SodSystem.jpg"
    alt="SodSystem.jpg" width='600' height='366' /\>

#### Parameters

Specific values used for our benchmark
calculation.

| Paramater         | Value                     | Description                                                           |
| :---------------- | :------------------------ | :-------------------------------------------------------------------- |
| γ                 | 1.4                       | Adiabatic Index (ratio of specific heats at constant pressure/volume) |
| ρ\<sub\>1\</sub\> | 1gcm\<sup\>-3\</sup\>     | Initial density in left hand partition                                |
| ρ\<sub\>2\</sub\> | 0.125gcm\<sup\>-3\</sup\> | Initial density in right hand partition                               |
| p\<sub\>1\</sub\> | 1dyncm\<sup\>-2\</sup\>   | Initial pressure in left hand partition                               |
| p\<sub\>2\</sub\> | 0.1dyncm\<sup\>-2\</sup\> | Initial pressure in left hand partition                               |
| E\<sub\>1\</sub\> | 2.5erg                    | Initial energy in left hand partition                                 |
| E\<sub\>2\</sub\> | 2.0erg                    | Initial energy in left hand partition                                 |
| cfl               | 0.3                       | Courant–Friedrichs–Lewy constant                                      |
| Dimensions        | 1                         | Number of dimensions                                                  |
| Equation of State | Adiabatic                 | \---                                                                  |
| geometry          | hydro1d                   | Value for geometry to use in the paramaters file                      |

#### Results

Currently passing the test.

  -  Graph of density as a function of position comparing torus with the
    analytical result. The result below is now torus v2 post Rhie-Chow.
    (Note, ignore that the key labels the torus result as "gaussian",
    this is something that I will update in the future but is currently
    not that important. You will have to trust that I am not trying to
    model a gaussian here).: \<br /\> \<img
    src="%ATTACHURLPATH%/sod\_rho.jpg" alt="sod\_rho.jpg" width='600'
    height='440' /\>

Torus is found to give agreement within 0.01 standard deviations of the
analytical result (σ = 0.007890994) which constitutes a pass of this
test. Note the mismatch between the computational and analytical results
near the discontinuities and the rarefraction wave (the main feature
which extends from x ~ 0.25 to ~ x = 0.5). This is an unavoidable side
effect of using a discrete grid for the calculations, which leads to
smearing out of the resulting function (known as numerical diffusion).
There are measures that can be taken to reduce this effect which are
implemented by torus - info on these will be added later.

  - A **movie** of the model - torus v1 only.
      - [sod\_shock.avi](%ATTACHURL%/sod_shock.avi)

<!-- end list -->

  - A 2D movie of a sod shock let loose in a box with reflective
    boundary conditions
      - [sod2DMovie.mpeg](%ATTACHURL%/sod2DMovie.mpeg)

-----

### 2.2. The Taylor-Sedov Blast Wave

The Taylor-Sedov blast wave is a shock emanating from a point source
within an ideal gas at constant density and zero initial velocity. The
theory has an interesting history, with Taylor using it to calculate a
reasonable estimate of the (classified) yield of the first American
nuclear test, from just a small number of images. This benchmark is
useful because it tests the stability and extent of numerical diffusion
of an algorithm when handling strong shocks (discontinuities). At time
t=0, a large amount of energy is dumped into a circular region, centred
on the origin, with radius 0.01cm. It is important that free
outflow/inflow boundary conditions are used in this model.

#### Parameters

Specific values used for our benchmark
calculation.

| Paramater             | Value                    |                                                           Description |
| :-------------------- | :----------------------- | --------------------------------------------------------------------: |
| ρ                     | 1gcm\<sup\>-3\</sup\>    |                                                               Density |
| γ                     | 1.4                      | Adiabatic Index (ratio of specific heats at constant pressure/volume) |
| E\<sub\>blast\</sub\> | 1erg                     |                                        Initial energy in blast region |
| E\<sub\>other\</sub\> | 1x10\<sup\>-5\</sup\>erg |                                    Initial energy in non-blast region |
| Equation of state     | Adiabatic                |                                                                  \--- |
| tend                  | 0.02                     |                                               End time for simulation |
| cfl                   | 0.005                    |                                      Courant-Friedrichs-Lewy constant |
| minDepthAMR           | 9                        |                               Minimum level of refinement of AMR grid |
| geometry              | sedov                    |                      Value for geometry to use in the paramaters file |

#### Results

I have run a high resolution (2048x2048), low cfl model on reduced time
and spatial scales to try and obtain a nice clean set of results. I
stupidly forgot to change the distance over which sedov.dat is dumped so
either need to re-run or use the vtk files to obtain 1-dimensional data
cuts, something I shall do shortly, but for now have some fine looking
vtks\!

  - The density distribution: \<br /\> \<img
    src="%ATTACHURLPATH%/rhoSedov.png" alt="rhoSedov.png" width='512'
    height='512' /\>

<!-- end list -->

  - Rhoe distribution: \<br /\> \<img
    src="%ATTACHURLPATH%/rhoeSedov.png" alt="rhoeSedov.png" width='512'
    height='512' /\>

<!-- end list -->

  - Hydrovelocity magnitude \<br /\> \<img
    src="%ATTACHURLPATH%/hydrovelSedov.png" alt="hydrovelSedov.png"
    width='512' height='512' /\>

Below are some old comparisons from lower resolution models. These will
be replaced shortly...

  - Density at t = 0.02s: \<br /\> \<img
    src="%ATTACHURLPATH%/FSedovRho.jpg" alt="FSedovRho.jpg" width='600'
    height='440' /\>

<!-- end list -->

  - Pressure: \<br /\> \<img src="%ATTACHURLPATH%/FSedovPressure.jpg"
    alt="FSedovPressure.jpg" width='600' height='440' /\>

<!-- end list -->

  - Velocity: \<br /\> \<img src="%ATTACHURLPATH%/FSedovVelocity.jpg"
    alt="FSedovVelocity.jpg" width='600' height='440' /\>

-----

### 2.3. The Kelvin-Helmholtz Instability

The Kelvin-Helmholtz (KH) benchmark that we run consists of two fluids
in contact at different density and velocity. The boundary separating
them is subject to a perturbation of the form:

**`u<sub>z</sub> = Asin(2π(x+1/2)/λ) where |z+0.25| < 0.025`**

See the parameters table below for the constant values.\<br\> This leads
to shear forces along the line of contact, which subsequently becomes
unstable and gives rise to a distinct set of spiral patterns (vortices).
This model uses periodic boundary conditions (i.e. it assumes that the
model is surrounded by a very similar system, or carries on
indefinitely). When we are analysing this model we look at the time at
which the vortices first form, since this can be calculated analytically
(the time is known at the Kelvin-Helmholtz timescale τ\<sub\>KH\</sub\>.
We also expect the system to eventually become unstable and essentially
look a big mess. For a wavelength of pertubation λ = 1/6 and material
velocities of +-0.5cms\<sup\>-1\</sup\> we get τ\<sub\>KH\</sub\> =
0.353.

#### Parameters

Specific values used for our benchmark
calculation.

| Paramater         | Value                    |                                                           Description |
| :---------------- | :----------------------- | --------------------------------------------------------------------: |
| γ                 | 5./3.                    | Adiabatic Index (ratio of specific heats at constant pressure/volume) |
| ρ\<sub\>1\</sub\> | 1gcm\<sup\>-3\</sup\>    |                                        Initial density of upper fluid |
| ρ\<sub\>2\</sub\> | 2gcm\<sup\>-3\</sup\>    |                                        Initial density of lower fluid |
| U\<sub\>1\</sub\> | \-0.5cms\<sup\>3\</sup\> |                                       Initial velocity in upper fluid |
| U\<sub\>2\</sub\> | \+0.5cms\<sup\>3\</sup\> |                                       Initial velocity in lower fluid |
| cfl               | 0.3                      |                                      Courant–Friedrichs–Lewy constant |
| A                 | 0.025                    |                                     constant in perturbation equation |
| λ                 | 1/6                      |                                             wavelength of pertubation |
| Equation of State | Adiabatic                |                                                                  \--- |
| geometry          | kelvin                   |                      Value for geometry to use in the paramaters file |

#### Results

See results below. We are forming vortices at approximately
τ\<sub\>KH\</sub\> and things become subsequently unstable which is
good. **Energy and mass conservation** checks give dE = +0.02953%, dM =
+0.00772%. These both seem to be acceptable levels of variation.

\* **Below:** The density distribution from our KH model. On the left we
have the Rhie-Chow interpolation model, on the right is the old model.
\<br /\> \<img src="%ATTACHURLPATH%/KHRHO.jpg" alt="KHRHO.jpg"
width='490' height='490' /\> \<img src="%ATTACHURLPATH%/oldrho.jpg"
alt="oldrho.jpg" width='490' height='490' /\>

\* **Below**: ρe distribution for KH model. On the left we have the new
version, on the right is the old one. Note the lack of checkerboard
pattern now that Rhie-Chow interpolation is used. Fantastic\! \<br /\>
\<img src="%ATTACHURLPATH%/KHRHOE.jpg" alt="KHRHOE.jpg" width='512'
height='512' /\> \<img src="%ATTACHURLPATH%/oldrhoe.jpg"
alt="oldrhoe.jpg" width='512' height='512' /\>

  - **See also**: Movies of ρ and ρe evolution - Fixed linear scale.
      - [rhofixed.mpeg](%ATTACHURL%/fixedrhoIII.mpeg):
      - [rhoefixed.mpeg](%ATTACHURL%/rhoefixed.mpeg): ρe using fixed
        "hot" colour scale

<!-- end list -->

  - Below is a movie taken with a perturbation that takes into account
    the ghost cell layers in the model. This simulation dumped over
    longer time steps, so everything seems to happen a lot more quickly
    than in the above 2 movies. It also runs to a much longer time such
    that it becomes unstable/
      - [KHFixedScale.mpeg](%ATTACHURL%/KHFixedScale.mpeg)
      - [rhoe.mpeg](%ATTACHURL%/rhoe.mpeg): rhoe.mpeg

-----

### 2.4. The Rayleigh-Taylor Instability

Rayleigh-Taylor (RT) instabilities form, for example, when there are two
fluids in the presence of a gravitational field and the denser of the
fluids is "on top". If the interface between the two fluids is
perturbed, then the denser material will flow downwards due to gravity
and the less dense material will be displaced upwards. This gives rise
to mushroom cloud like structure(s) which may also exhibit
Kelvin-Helmholtz instabilities.

#### Parameters

Specific values used for our benchmark
calculation.

| Paramater         | Value                  |                                                           Description |
| :---------------- | :--------------------- | --------------------------------------------------------------------: |
| γ                 | 7./5.                  | Adiabatic Index (ratio of specific heats at constant pressure/volume) |
| ρ\<sub\>1\</sub\> | 2gcm\<sup\>-3\</sup\>  |                                        Initial density of upper fluid |
| ρ\<sub\>2\</sub\> | 1gcm\<sup\>-3\</sup\>  |                                        Initial density of lower fluid |
| U\<sub\>1\</sub\> | 0.0cms\<sup\>3\</sup\> |                                       Initial velocity in upper fluid |
| U\<sub\>2\</sub\> | 0.0cms\<sup\>3\</sup\> |                                       Initial velocity in lower fluid |
| cfl               | 0.3                    |                                      Courant–Friedrichs–Lewy constant |
| Dimensions        | 2                      |                                                  Number of dimensions |
| Equation of State | Adiabatic              |                                                                  \--- |
| geometry          | rtaylor                |                      Value for geometry to use in the paramaters file |

#### Results

  - **Below:** A snapshot from the Rayleigh-Taylor instability model
    showing a high density "mushroom" penetrating the low density
    region. This displaces low density material, which moves above the
    initial line of contact between the fluids at y=0.\<br /\> \<img
    src="%ATTACHURLPATH%/RayleighTaylor.jpg" alt="RayleighTaylor.jpg"
    width='512' height='512' /\>

-----

### 2.4. Radiation Hydrodynamics Benchmark - "hii\_test"

This benchmark was established by in an effort by Iliev et al. to
compare radiative transfer codes in preparation for use in a
cosmological context. It comprises a constant density system of neutral
Hydrogen. At time t=0 an ionising source is turned on in the bottom
corner (equivalent to a blackbody at 10\<sup\>5\</sup\>K). This causes
ionisation and sweeps up material in a manner which can be compared with
other codes. The model runs by initially performing a photoionization
calculation which, with the parameters ascribed by the benchmark, should
give a Stromgren radius of about 5.4kpc. It then performs sequential
photoionization and hydrodynamics steps for the rest of the simulation.
The output at 10, 30, 100, 200 and 500 MYr are to be compared with
existing codes.

This benchmark is currently running. Full details of the group of tests
that this benchmark belongs to can be found at:
<http://www.cita.utoronto.ca/~iliev/rtwiki/doku.php?id=tests>

#### Some Info: R, D and M-type phases

In 1954 Oort and Spitzer proposed that an interstellar cloud could be
accelerated by an ionization front that impinges upon it. In the same
year Kahn published a paper which provided a mathematical description of
the process of this acceleration. He imagined a vacuum on the left hand
side and an atomic Hydrogen cloud on the right hand side of his system.
Ionizing radiation propagates from left to right to impinge upon the
cloud. For a fixed density cloud, Kahn found (via simple consideration
of the conservation equations and appropriate thermodynamic properties
of the gas) that there were a range of outcomes depending on the
intensity of the radiation.

If the intensity is very weak, then it will be unable to support the
Hydrogen cloud and the material will propagate in the -x direction
(essentially expanding into vacuum) This is known as D-type expansion (D
stands for dense). As we increase the intensity there will eventually be
a point at which the pressure due to the radiation field matches that of
the material and motion in the -x direction will be halted, this is
called D-critical. Yet further increase in intensity will cause a shock
wave to be emitted into the neutral material, which moves faster than
the ionization front and leads to compression of the region between the
shock front and the ionization front, in this instance the Ionization
front never propagates into undisturbed, fully neutral gas and is called
M-type. Increasing the intensity further, there comes a point when the
Ionization front matches the speed of the shock wave, this is called
R-critical (R stands for rarefied). Finally, any further increase in
intensity leades to the Ionization front propagating faster than the
shock wave in what is called R-type expansion. Under R-type conditions
there is little induced motion of the system because everything is
ionized very quickly (a name for this is a weak detonation front).

The names Dense and Rarefied are used because if we considered constant
intensity, D-type would occur when the radiation impinges upon dense
material and R-type would occur when the radiation impinges upon
rarefied material.

In the model that is being run here, the R-critical position is at ~5kpc
(this is a rough estimate). Material within this radius will be ionized
very quickly (i.e. as soon as the I-front reaches it). See the movie in
the results section for an example of an expanding I-front.

#### Parameters

Specific values used for our benchmark calculation. Currently
incomplete

| Parameter                 | Value                                   | Description                                                                                                           |
| :------------------------ | :-------------------------------------- | :-------------------------------------------------------------------------------------------------------------------- |
| γ                         | 5 / 3                                   | Adiabatic Index (ratio of specific heats at constant pressure/volume)                                                 |
| T\<sub\>eff\</sub\>       | 10\<sup\>5\</sup\>K                     | Source Temperature                                                                                                    |
| R\<sub\>\*\</sub\>        | 0.86R\<sub\>sol\</sub\>                 | Source Radius (yes, I am aware this is tiny - but it is required to get the correct value of N\<sub\>γ\</sub\> below) |
| n\<sub\>H\</sub\>         | 10\<sup\>-3\</sup\>cm\<sup\>-3\</sup\>  | Initial hydrogen density                                                                                              |
| T\<sub\>o\</sub\>         | 100K                                    | Starting Temperature                                                                                                  |
| cfl                       | 0.3                                     | Courant–Friedrichs–Lewy constant                                                                                      |
| N\<sub\>γ\</sub\>         | 5x10\<sup\>48\</sup\>s\<sup\>-1\</sup\> | Total number of photons emitted per second from source                                                                |
| Grid Size                 | 15kpc (4.6d21 cm)                       | Size of computational domain, including ghosts                                                                        |
| hOnly                     | True                                    | This model only considers neutral and ionised Hydrogen                                                                |
| runTime                   | 500MYr                                  | Running time for the simulation                                                                                       |
| minDepthAMR (maxDepthAMR) | 7                                       | Max refinement, corresponds to 128x128x128 pixels                                                                     |
| Dimensions                | 3                                       | Number of dimensions                                                                                                  |
| Equation of State         | Adiabatic                               | Equation of state of the gas                                                                                          |
| geometry                  | hii\_test                               | Value for geometry to use in the paramaters file                                                                      |

#### Results

  - The latest runs are shown below. The top figure includes early
    times, wheres the bottom zooms in on the region that is of more
    interest (at present at least) - once the Ifront has reached the
    Stromgren radius.

<!-- end list -->

  - **Below:** Evolution of Ifront from early times. The analytical
    solution shown is that for when the I front position is greater than
    the Stromgren radius. The diagonal line towards the left of the plot
    is simply the distance travelled by light at the current simulation
    time **`cdt`**. \<br /\> \<img src="%ATTACHURLPATH%/hii\_all.jpg"
    alt="hii\_all.jpg" width='720' height='504' /\>

We can see that initially the I-front advances at roughly the speed of
light and then tapers off as it approaches the Stromgren radius. There
is a proper analytical solution for this region but my current version
of the code should not be able to handle it (this will be rectified
soon). The tapering off may well be because I have not propagated enough
photons or performed enough iterations... This will be well worth
investigating\!

  - **Below:** Zoomed in on the post Stromgren radius evolution. The
    agreement is pretty good and seems to only get better with time.
    \<br /\> \<img src="%ATTACHURLPATH%/hii\_zoom.jpg"
    alt="hii\_zoom.jpg" width='720' height='504' /\>

This model uses maxDepthAMR 6, it considers a star at 40000K at an
initial Hydrogen number density of 100cm\<sup\>-3\</sup\>.

  - **Below:** A movie showing the propagation of the ionization front
    at early times during the simulation. This movie is zoomed in on a
    5pc box about the source. A quick estimate of the time it should
    take the ionization front to reach the boundary of the box (along
    the axes) is obtained by simply dividing the 5pc distance by the
    speed of light. In doing this one obtains a first estimate of just
    over 17years, or slightly over 5x10^8 seconds. There is a good
    agreement with this rough calculation in the movie below.

[shortIfront.mpeg](%ATTACHURL%/shortIfront.mpeg):

\-- Main.ThomasHaworth - 25 Nov 2010

### 3.1. Gravity Solver Testing

The gravity solver testing began by setting up a uniform density sphere
of finite radius in a region of much lower density. Running the
simulation with this set-up caused the sphere to rapidly expand outwards
into the surrounding region. This resulted in a series of files showing
the density at different distances at different time intervals. Once
this has reached equilibrium, it can be compared against an n=1
polytrope to show density distribution across the region.\<br /\>

\<img src="%ATTACHURLPATH%/TorusPolytropeComparison.jpg"
alt="TorusPolytropeComparison.jpg" width='841' height='535' /\>

A polytrope is a solution to the Lane-Emden equation in which the
pressure is dependent upon the density. Polytropes give good
approximations of the density of a region depending upon the initial
conditions. As the density distribution calculated by torus is similar
to that for an n=1 polytrope, it shows that the n=1 polytrope is a good
approximation to use in these circumstances.

The gravity solver can also be tested by comparing its solutions for
gravitational potential against ones derived analytically using the same
initial conditions.\<br /\>

\<img src="%ATTACHURLPATH%/TorusGravityComparison-2.jpg"
alt="TorusGravityComparison-2.jpg" width='725' height='407' /\>

This plot shows gravitational potential data from a torus simulation for
a uniform density sphere in low density space at time t=0, plotted
against radius. It also shows analytical solutions for gravitational
potential, calculated using the same conditions torus used. The two
plots are virtually identical, showing that torus' solutions for
gravitational potential are accurate.

\-- Main.AdamRoberts - 17 Jan 2011 -- Main.MichaelStewart - 17 Jan 2011

%META:FILEATTACHMENT{name="sod\_shock.avi" attr="" autoattached="1"
comment="" date="1290705416" path="sod\_shock.avi" size="3292592"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RayleighTaylor.jpg" attr="" autoattached="1"
comment="" date="1291714590" path="RayleighTaylor.jpg" size="87311"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="oldrho.jpg" attr="" autoattached="1"
comment="" date="1290705755" path="oldrho.jpg" size="212857"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="fixedrhoIII.mpeg" attr="" autoattached="1"
comment="" date="1290706146" path="fixedrhoIII.mpeg" size="13996689"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="shortIfront.mpeg" attr="" autoattached="1"
comment="" date="1290706032" path="shortIfront.mpeg" size="6724452"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod2DMovie.mpeg" attr="" autoattached="1"
comment="" date="1290705521" path="sod2DMovie.mpeg" size="35799126"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="TorusGravityComparison-2.jpg" attr=""
autoattached="1" comment="" date="1295280647"
path="TorusGravityComparison-2.jpg" size="77772" user="Main.AdamRoberts"
version="1"}% %META:FILEATTACHMENT{name="KHRHO.jpg" attr=""
autoattached="1" comment="" date="1290705785" path="KHRHO.jpg"
size="144260" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovPressure.jpg" attr="" autoattached="1"
comment="" date="1290705602" path="FSedovPressure.jpg" size="19504"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoSedov.png" attr="" autoattached="1"
comment="" date="1296465333" path="rhoSedov.png" size="58032"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="hydrovelSedov.png" attr="" autoattached="1"
comment="" date="1296465368" path="hydrovelSedov.png" size="72947"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhofixed.mpeg" attr="" autoattached="1"
comment="" date="1290705906" path="rhofixed.mpeg" size="15904495"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovRho.jpg" attr="" autoattached="1"
comment="" date="1290705615" path="FSedovRho.jpg" size="20442"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="BestYet-0.png" attr="" autoattached="1"
comment="" date="1293048391" path="BestYet-0.png" size="9093"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="fromStromgren.jpg" attr="" autoattached="1"
comment="" date="1292518235" path="fromStromgren.jpg" size="24234"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="TorusPolytropeComparison.jpg" attr=""
autoattached="1" comment="" date="1295282239"
path="TorusPolytropeComparison.jpg" size="59827" user="Main.AdamRoberts"
version="1"}% %META:FILEATTACHMENT{name="rhoeSedov.png" attr=""
autoattached="1" comment="" date="1296465353" path="rhoeSedov.png"
size="65567" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoe.mpeg" attr="" autoattached="1"
comment="" date="1297335331" path="rhoe.mpeg" size="22217761"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod\_rho.jpg" attr="" autoattached="1"
comment="" date="1290705357" path="sod\_rho.jpg" size="30032"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="SodSystem.jpg" attr="" autoattached="1"
comment="" date="1290705292" path="SodSystem.jpg" size="32774"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="hii\_zoom.jpg" attr="" autoattached="1"
comment="" date="1294255181" path="hii\_zoom.jpg" size="28307"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="hii\_all.jpg" attr="" autoattached="1"
comment="" date="1294255155" path="hii\_all.jpg" size="37103"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="oldrhoe.jpg" attr="" autoattached="1"
comment="" date="1290705771" path="oldrhoe.jpg" size="362695"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KHRHOE.jpg" attr="" autoattached="1"
comment="" date="1290705805" path="KHRHOE.jpg" size="108922"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KHFixedScale.mpeg" attr="" autoattached="1"
comment="" date="1290705940" path="KHFixedScale.mpeg" size="47489950"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Ipostion.jpg" attr="" autoattached="1"
comment="" date="1291136309" path="Ipostion.jpg" size="29070"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovVelocity.jpg" attr="" autoattached="1"
comment="" date="1290705631" path="FSedovVelocity.jpg" size="24354"
user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoefixed.mpeg" attr="" autoattached="1"
comment="" date="1290705888" path="rhoefixed.mpeg" size="13295925"
user="Main.ThomasHaworth" version="1"}%
