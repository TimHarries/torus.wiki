%META:TOPICINFO{author="ThomasHaworth" date="1307618716" format="1.1"
reprev="1.1" version="1.1"}% %META:TOPICPARENT{name="TomsDump"}%

# Hydrodynamics

Some unspectacular first 3D adaptive mesh movies. Some more interesting
models are currently being run:

  - [3DsodRho.mpeg](%ATTACHURL%/3DsodRho.mpeg): 3DsodRho.mpeg

<!-- end list -->

  - [3Dsodmesh.mpeg](%ATTACHURL%/3Dsodmesh.mpeg): 3Dsodmesh.mpeg

TORUS performs hydrodynamics calculations using a Eulerian grid-based
algorithm. Here an overview of some of the processes behind this
algorithm is given. This will be fleshed out and improved over time. If
further information is required, see Dullemond 2007 or contact me at
<haworth@astro.ex.ac.uk>. Almost all of the hydrodynamics components of
TORUS are stored in the module hydrodynamics\_mod.F90.

### How To Include Hydrodynamics

To perform a Hydrodynamics calculation, simply include the line

**`hydrodynamics T`**

in your parameters.dat file.

## 1\. The Basic Equations

Eulerian hydrodynamics considers a control volume in space through which
the conservation of various physical quantities gives rise to equations
that describe the flow of material. Once derived, these equations apply
to any arbitrary choice of control volume and so can be used to describe
the behaviour of any location in a system.

The first and most simple equation is that of the conservation of mass
(also known as the continuity equation). It works on the assumption that
the only way for material of density **`ρ`**, velocity **`u`**, to pass
in or out of some choice of control volume dV; is by moving through the
surface of that volume dS;

**`∂(ρ)/∂(t) + ∇.(ρu) = 0`**

This equation tells us that when the flow of material strongly converges
or diverges, the rate of change of density in that region of space
changes rapidly with a sign appropriate to convergence/divergence.

The second equation is that of conservation of momentum, or Newton's
second law. As well as considering the effects of material passing
through a control volume surface, this equation also needs to account
for pressure **`P`** exerted on the control volume surface by
surrounding material. This leads to the following:

**`∂(ρu)/∂(t) + ∇.(ρuu) + ∇(P) = 0`**

Finally, the conservation of energy consideration follows the same line
of reasoning as above to obtain:

**`∂(ρe<sub>tot</sub>)/∂(t) + ∇.((ρe<sub>tot</sub> + P)u) = 0`**

For full derivations, the reader is directed to Dullemond (2008) and
Zel’Dovich and Raizer(1967).

## 2\. Equation To Computation

To make use of the above equations in a computer model they need to be
discretized, since a computer cannot handle continuous (infinitely
valued) equations. That is, a calculation is performed using a finite
number of "cells" (called a grid) within which quantities can be stored.
These quantities will be moved between cells (advected) in a manner
determined by discrete versions of well known physical equations.

As example of the basic idea, consider the first Eulerian hydrodynamics
equation, the continuity equation. In one-dimensional discrete form we
have:

**`(ρ<sub>i</sub><sup>n+1</sup> - ρ<sub>i</sub><sup>n</sup>)/dt = -
((ρ<sub>i+1</sub><sup>n</sup> *
u<sub>i+1</sub><sup>n</sup>)-(ρ<sub>i-1</sub><sup>n</sup>*u<sub>i-1</sub><sup>n</sup>))/(x<sub>i+1</sub>
– x<sub>i-1</sub>)`**

instead of (remember, in one dimension):

**`∂(ρ)/∂(t) = - ∂(ρu)/∂x`**

So **`q<sub>i</sub>`** is the i\<sup\>th\</sup\> cell centre (grid
point) and **`q<sup>n</sup>`** is that point at time step n. This
equation can be rearranged to work out the density at the next time step
**`ρ<sub>i</sub><sup>n+1</sup>`**. This apparently simple procedure can
get very complicated, for example the choice for **`dx`** in a
differential equation is important, since for a one directional flow
(e.g. a river) a downstream event should not affect the upstream state
of the river.

TORUS uses a generic advection subroutine advectq (updateCellq), to
which the flux of any physical quantity can be passed. The actual
advection is given by:

**`thisoctal%q_i(subcell) = thisoctal%q_i(subcell) - dt *
(thisoctal%flux_i_plus_1(subcell) - thisoctal%flux_i(subcell)) /
(thisoctal%x_i_plus_1(subcell) - thisoctal%x_i(subcell))`**

This looks similar to the discrete version of the continuity equation
above (where the flux is **`ρu`**). A difference here is the choice of
dx where we use **`(x<sub>i+1</sub> - x<sub>i</sub>)`** instead of
**`(x<sub>i+1</sub> - x<sub>i-1</sub>)`**. The choice used by TORUS is
called an upstream-differencing scheme, the other is called a
centered-differencing scheme and can be numerically unstable.

## 3\. Flux limiting

One can improve the accuracy of models by making some assumption as to
how quantities vary between cell centres (as opposed to assuming that
they are uniform). Caution needs to be taken when doing this, however,
since where sharp gradients or discontinuities appear an assumption of
linear progression can gives rise to "overshoots". This is best
illustrated using Figure 4.3 from Dullemond lecture notes:

\<img src="%ATTACHURLPATH%/Overshoot.png" alt="Overshoot.png"
width='722' height='180' /\>

This figure demonstrates how assuming a linear variation in a quantity
between cells (called a piecewise linear scheme) can give rise to
instabilities. The left hand plot shows the assumed slope and the right
hand plot shows how this actually modifies the cell-centre value for q.

To avoid overshoots where there is a strong gradient in some quantity
(e.g. a shock) codes make use of something called a flux limiter (or,
slightly differently, a slope limiter).

TORUS makes use of the superbee flux limiter, which poses a condition on
the flux **`φ<sub>i</sub><sup>n</sup>`** according to:

**`a = min(1.d0, 2.d0*thisoctal%rlimit(subcell))`**

**`b = min(2.d0, thisoctal%rlimit(subcell))`**

**`φ = max(a, b, 0)`**

where rlimit is given by:

If **`u<sub>i-1/2</sub> ≥ 0`** then

**`rlimit = (q<sup>n</sup><sub>i-1</sub> -
q<sup>n</sup><sub>i-2</sub>)/(q<sup>n</sup><sub>i</sub> -
q<sup>n</sup><sub>i-1</sub>)`**

Else if **`u<sub>i-1/2</sub> ≤ 0`** then

**`rlimit = (q<sup>n</sup><sub>i+1</sub> -
q<sup>n</sup><sub>i</sub>)/(q<sup>n</sup><sub>i</sub> -
q<sup>n</sup><sub>i-1</sub>)`**

### 3.1 Do I need to do anything?

No. However you can specify which flux limiter you would like to use in
the parameters file. Simply include the line

**`limitertype vanleer`**

replacing "vanleer" with whatever flux limiter you would like to use. At
present the only available flux limiters available are the
**`superbee`** (default) and **`vanleer`**. More will probably be added
in the future.

## 4\. Rhie Chow Interpolation

In a scheme where pressure is calculated by considering the difference
between the i+1th and i-1th cells we can be left with two decoupled
pressure fields. This gives rise to a “checkerboard effect” and
essentially leaves one with half the resolution that they are otherwise
computing. To get around this, as TORUS had to, one can use Rhie Chow
interpolation.

Rhie chow interpolation works by finding the pressure at the cell
interfaces. That is, the pressure at i+1/2 is found by linearly
interpolating between the ith and i+1th cells. The pressure difference
at the cell boundaries is then used to calculate the resultant force on
any quantity within the cell.

This is best illustrated by looking at an example, the one here shadows
that of David Apsley in his notes on the momentum equation
(<http://personalpages.manchester.ac.uk/staff/david.d.apsley/lectures/comphydr/momentum.pdf>).

Consider a bunch of cells for which their unitless velocities and
pressures are labelled underneath:

\<img src="%ATTACHURLPATH%/Cells.png" alt="Cells.png" width='417'
height='167' /\>

Now, assuming a 1D system in which material is flowing from left to
right our job is to work out the advecting velocity at the interface
marked "A" by:

  - a) Linear Interpolation
  - b) Rhie Chow interpolation with P? = 0.6. In this case the P=0.8 is
    a local pressure maximum.
  - c) Rhie Chow interpolation with P? = 0.9. In this case there is a
    constant pressure gradient.

We are told in Apsley's notes that the velocity is modified by a
pressure induced velocity term **`u' = u + 4ΔP`**.

a) When we linearly interpolate the velocities, the velocity at A
(denoted **`u<sub>i+1/2</sub>`**) is simply **`u<sub>i+1/2</sub> =
(u<sub>i+1</sub> + u<sub>i</sub>)/2`**. In this case that gives us a
velocity at A of **`(3+2)/2 = 2.5`**.

b) To find the interface velocity using the Rhie-Chow method we do the
following to get **`u<sub>i+1/2</sub> = 2.8`**:

\<img src="%ATTACHURLPATH%/RC1.png" alt="RC1.png" width='417'
height='349' /\>

We can see that here the velocity at the interface has increased in
comparison to the linear velocity interpolation because it takes the
local pressure maximum into account.

c) In this case there is a constant gradient pressure field. The
Rhie-Chow calculation is performed below:

\<img src="%ATTACHURLPATH%/RC2.png" alt="RC2.png" width='417'
height='349' /\>

In this instance one obtains precisely the same result as would be given
via linear interpolation\! This is because we have a **constant pressure
gradient**.

### 4.2 How To Use Rhie-Chow?

Rhie-Chow interpolation is turned on by default, it can be turned off
though it is not recommended.

To do so, in the parameters.dat file, use:

**`rhiechow F`**

## 5\. Boundary Conditions

The equations that are presented above imply that the algorithm requires
that at the **`i<sup>th</sup>`** cell we also have a knowledge of the
**`i-2<sup>th</sup>`** through to **`i+1<sup>th</sup>`** cells. The
computational grid therefore needs to be big enough at all points to
provide the extra cells. This gives rise to the need for “ghost cells”
cells which contribute nothing to the evolution of the system but store
appropriate quantities for other advecting cells to use. There are
various different schemes for implementing ghost cells, depending on the
nature of the boundary for the simulation. Some of the boundaries that
can be included in a model run by TORUS are outlined below. Note that
these can be combined so that different boundary conditions apply to
different boundaries. In TORUS, each condition has a code associated
with it, which shall be given
below.

### 5.1 Reflective boundaries If the boundaries are reflective then material impinging upon the boundary will have its velocity altered so that it is reflected. In multidimensional (N\_dimensions \>1) models this does not simply involve reversing the sign of the particle velocity, but most consider the incident angles (like reflection in optics).

In a reflective scheme the ghost cells mirror the adjacent boundary
cells as shown in the image below, where ghost cells are in yellow.

\<img src="%ATTACHURLPATH%/REFLECTING.png" alt="REFLECTING.png"
width='360' height='74'
/\>

### 5.2 Periodic Periodic boundaries are used when it can be assumed that the material outside of the computational domain is very similar to that within it. Another way of thinking about this is to assume that your system can extend infinitely in either direction. When material passes through the right hand periodic boundary of a system, it then re-emerges on the left hand side of the system. Ghost cells faciliatate this by copying the boundary cells at the other end of the grid:

\<img src="%ATTACHURLPATH%/periodic.png" alt="periodic.png" width='490'
height='74' /\>

Again, ghost cells are in
yellow.

### 5.3 Free outflow/no inflow Under a free outflow/no inflow scheme, material is allowed to pass out through the simulation boundary, but no material can pass back through into the simulation grid.

### 5.4 How To Specify Boundary Conditions

In the parameters file, there are up to six boundaries that should be
specified (depending on the dimensionality of your problem). These are

**`xplusboundstring`**

**`xminusboundstring`**

**`yplusboundstring`**

**`yminusboundstring`**

**`zplusboundstring`**

**`zminusboundstring`**

The options for boundary conditions
are:

**`reflecting`**

**`periodic`**

**`shock`**

**`freeOutNoIn`**

and

**`constDenNoVel`**

## 6\. More Physics The idealised equations given above are a simple and miss out quite a lot of physics. They are handy however, since the addition of further physics simply involves adding terms to the RHS of the equations (you can think of them as source terms).

\-- Main.ThomasHaworth - 13 Dec 2010

  - [orangeHot.mpeg](%ATTACHURL%/orangeHot.mpeg): orangeHot.mpeg

\-- Main.ThomasHaworth - 09 Jun 2011
