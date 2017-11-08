%META:TOPICINFO{author="ThomasHaworth" date="1314282374" format="1.1"
version="1.3"}% %META:TOPICPARENT{name="TorusUserManual"}%

# Unit Directory

It is now possible to specify the units for certain variables in
parameters.dat. This is still in the early stages, more quantities are
being updated to include this all the time and the quantities for which
units can be specified should be indicated in the [A list of Torus input
parameters](InputParameters) section.

Any comments, problems or feedback email <haworth@astro.ex.ac.uk> .

Key Files:

  - inputs\_modV2.F90
  - units\_mod.f90

## Available units Case sensitive

### Distances

  - Default value: 10^10 Centimetres
  - cm - 10^10 centimetres
  - m - 10^10 metres
  - au - Astronomical units
  - pc - parsecs
  - rSol - solar radii

### Wavelengths

  - Default value: Angstroms
  - A - Angstroms
  - nm - Nanometers
  - um - Microns
  - mm - Millimetres

### Dust grain sizes

  - Default value: microns
  - A - Angstroms
  - nm - Nanometers
  - um - Microns
  - mm - Millimetres

### Angles

  - Default value: radians
  - rad - radians
  - deg - degrees
  - arcmin - arcminutes
  - arcsec - arcseconds

### Masses

  - Default value: grams
  - g - grams
  - mSol - solar masses
  - kg - kilograms

### Time

  - Default: seconds
  - s - seconds
  - yr - years
  - kyr - kiloyears
  - Myr - megayears

### Temperature

  - Default: Kelvin
  - K - Kelvin

### Luminosity

  - Default: Ergs per second
  - ergsec - ergs per second
  - lSol - solar luminosities

### Velocities

  - Default: cm s^-1
  - cms - cm s^-1
  - ms - m s^-1
  - kms - km s^-1
  - c - fraction of light speed

### Densities

## Unit Types (for developers)

Torus performs calculations using cgs units, each kind of physical
quantity has different units that torus will use. When adding new
quantities to inputs\_mod you are therefore required to specify a unit
type, this is the third quantity passed in a call to getUnitDouble for
example:

``` 
       call getUnitDouble(keyword, sourceTeff(i), "temperature", cLine, fLine, nLines, &
            "Source temperature (K) : ","(a,f8.0,a)",1.d0, ok, .true.)
```

where the unit type is "temperature". Other unit types are:

  - distance
  - wavelength
  - dust
  - angle
  - mass
  - time
  - temperature
  - luminosity

More may be required.

\-- Main.ThomasHaworth - 18 Aug 2011
