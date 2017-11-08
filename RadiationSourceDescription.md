%META:TOPICINFO{author="JoshHamilton" date="1423496519" format="1.1"
reprev="1.6" version="1.6"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Defining radiation sources

The torus grid may be illuminated by one or more radiation sources
(normally stars). These sources provide what is essentially a boundary
condition to the radiation field. Sources are described by a position,
radius, effective temperature, mass, and a spectral energy distribution.

The number of radiation sources in the defined by the **`nsource`**
integer keyword which must be specified in the input deck. Each source
is then defined by a set of keywords appended with the source number
(i.e. **`radius1`** refers to the radius of source number 1,
**`radius2`** is the radius of the second source etc).

The source position needs to be specified. The **`sourcepos`** keyword
expects three double precision numbers corresponding to the source's
(x,y,z) coordinate (remember the code distance units are
10\<sup\>10\</sup\>cm). If the source is placed on the edge or corner of
a grid then all photon packets emerge in the grid space and are
appropriately weighted. The source mass is specified by **`mass`** and
the units are solar masses. Similar the source radii are specified using
the **`radius`** keyword, with units of the solar radius. The effective
temperature of the source is given in Kelvins with **`teff`**.

The SED of the source can be defined in a number of ways by using the
**`contflux`** keyword. Setting **`contflux blackbody`** gives a Planck
function SED. Setting **`contflux somefilename.dat`** will read the SED
from **`somefilename.dat`**. The SED file should contain two columns,
the first of which should be wavelength or frequency and the second
flux. Wavelengths should be in angstroms and fluxes should be in either
erg/s/cm\<sup\>2\</sup\>/angstrom (for wavelength space) or
erg/s/cm\<sup\>2\</sup\>/Hz (for frequency space files). The code works
out itself whether the file is wavelength or frequency space and will
warn you if it has to perform a conversion. The flux file should be
space delimited and should not contain tabs.

Sources can also be read in from a file in the TORUS directory. This
file is called **`inputstar.dat`** and contains the following
information in a table: Stellar Mass (in Msol), Stellar Temperature
(Kelvin), Stellar Radius (in Rsol) and Position in x, y and z (in
10\<sup\>10\</sup\>cm). To use this file one must use the parameter
**`readstars`** and set `nstar` to the number of stars.

The final option for the **`contflux`** keyword is **`contflux kurucz`**
which will interpolate in the Kurucz LTE model atmosphere grid using the
given **`teff`** and the mass and radius to get *log g*. You can now
also specify **`contflux tlusty`** to use the non-LTE metal line
blanketed models from the tlusty code (the full SED). The default
metallicity for the tlusty models used by torus is solar, however you
can use half or double solar by specifying **`metallicity 0.5`** or
**`metallicity 2.0`** respectively.

In some modes each source will be defined by a surface across which the
temperature (and therefore surface brightness) can vary. This is useful
to simulate accretion hot spots for example.

| **Parameter** | **Units** | **Description**
|

|             |                   |                                                                                    |  |           |         |                                  |
| ----------- | ----------------- | ---------------------------------------------------------------------------------- |  | --------- | ------- | -------------------------------- |
| nsource     |                   | The number of radiation sources                                                    |  | sourcepos | 10^10cm | (x,y,z) coordinate of the source |
| mass        | solar masses      | The source mass                                                                    |
| radius      | solar radii       | The source radius                                                                  |
| teff        | K                 | The source effective temeprature                                                   |
| contflux    |                   | SED distribution, either **`blackbody`**, **`kurucz`**, **`tlusty`** or a filename |
| metallicity | solar metallicity | default is 1.0, other options are 0.5 or 2.0. Only works with tlusty grids.        |
| readstars   |                   | Read in stars from **`inputstar.dat`**                                             |
| nstar       |                   | Number of stars to read in                                                         |

\-- Main.TimHarries - 06 Jan 2011 -- Main.JoshHamilton - 25 Nov 2014
