%META:TOPICINFO{author="AliciaAarnio" date="1488167990" format="1.1" version="1.8"}%
%META:TOPICPARENT{name="TorusUserManual"}%
---++ ttauri geometry

Setting ==geometry ttauri== provides a geometry for protostellar accretion and outflow. This geometry can be
broken down into three components:

   * The magnetosphere. A dipole magnetosphere that can have a dipole offset compared to the rotation axis (always the z-direction). The footprints of the magnetospheric accretion stream produce hotspots on the surface of the protostar (assumed to be source number one, placed at the origin).

   * The disc wind. A bipolar-style outflow whose direction and launch annulus can be altered (per [[http://adsabs.harvard.edu/abs/1995MNRAS.273..225K][Knigge et al., 1995]]). 

   * A dusty accretion disc. This is a standard alpha disc with a curved (Isella and Natta style) inner rim.

Each component can be present/absent from the geometry. Radiative equilibrium can be solved for the dusty disc, while statistical equilibrium for
pure hydrogen can be solved for the  wind and magnetosphere. Subsequently data cubes for particular line transitions can be calculated, along with
emission line spectra. The continuum emission  from the inner rim can be included as a boundary condition for the radiation field.

---++ Magnetosphere parameters

| *Parameter*  | *Units* | *Description*  |
| ttaurimag |              | Set to T to include a T Tauri magnetosphere  |
| mdotpar1 | solar masses per year| The accretion rate |
| ttaurirstar  | solar radii                       | The radius of the protostar (must be same as radius1) |
| ttaurimstar | solar masses                 | The mass of the protostar (must be the  same as mass1) |
| ttauririnner | stellar radii   | The inner radius of the magnetosphere at the midplane |
| ttaurirouter | stellar radii   | The outer radius of the magnetosphere at the midplane |
| ttauridiskheight | stellar radii | ?? |
| mdottype     | constant       | constant accretion rate |
| isotherm      |                       | Set to T to use an isothermal temperature structure for the magnetosphere |
| isothermtemp  | Kelvin       | Isothermal temperature of the magnetosphere |
| usehartmanntemp |            | Set to T to use a Hartmann-style temperature structure for the magnetosphere |
| maxharttemp | Kelvin | Maximum of Hartmann temperature |
| dipoleoffset | degrees | Dipole offset |
| thotspot | Kelvin | Hot spot temperature |
| lxoverlbol | Bolometric Luminosities | X-ray luminosity |
| maxcellmass | grams | Maximum cell mass after splitting |
| mdottype | | Default is constant |
| enhance | | Set to T to include accretion enhancement |
| mdotparN | solar masses per year | N ranges from 1-6; for constant accretion, only set mdotpar1 |
| holeradius | stellar radii | Size of hole in geometrically thin, optically thick disk |
| curtainsphi1s | degrees | First accretion curtain, start angle phi |
| curtainsphi1e | degrees | First accretion curtain, end angle phi |
| curtainsphi2s | degrees | Second accretion curtain, start angle phi |
| curtainsphi2e | degrees | Second accretion curtain, end angle phi |


---++ Disc wind parameters

| *Parameter*  | *Units* | *Description*  |  
| ttauriwind      |             | Set to T to add a disc wind |
| DW_theta       | degrees | Launch angle for wind (90 is perpendicular to disc) |
| DW_Twind      | Kelvin    | Isothermal temperature of the wind |
| DW_Tmax | K | Temperature of disc at inner radius |
| DW_Mdot        | solar masses per year | Wind mass-loss rate |
| DW_alpha       | -           | Exponent in the mass-loss rate per unit area |
| DW_beta         | -           | Exponent in beta-velocity law | 
| DW_gamma    | -           | Exponent in the disc wind temperature law |
| DW_f              | - | Scaling of asymptotic terminal velocity; default 2.0 |
| DW_Rs            | DW_Rmin | Effective wind acceleration length; default 50xRmin |
| oldwindunits | | If T, use old units; default: F. Old/new listed below as affected |
| DW_Rmin       | ttaurirouter/stellar radii | Minimum radius for launch annulus |
| DW_Rmax      | ttaurirouter/stellar radii | Maximum radius for launch annulus |
| DW_d | DW_Rmin/stellar radii | Wind source displacement radius | 

---++ Dusty disc parameters 

| *Parameter*  | *Units* | *Description*  |  
| ttauridisc         |               | Set to T to add a dusty alpha disc |
| rinner               | stellar radii | The inner disc radius |
| router               | AU | The outer disc radius |
| rsub                 | stellar radii | Sublimation radius |
| disctemp          | K | Disc temperature inside sublimation radius |
| discpower        |    | Disc temperature power law index inside  sub radius |
| height              | AU | The disc  scale height at 100 AU |
| mdisc               | solar masses | The disc mass |
| alphadisc         |    | The density goes as rho^-alpha |
| betadisc           |    | The scaleheight goes as h^beta |
| epsilon             |    | ratio of Planck mean opacity at stellar and inner disc temperatures |
| ttauriwarp | | Set to T to include warped disc around magnetosphere |
| hoverr | | Warped disc H/R |
| midplanetemp | K | Blackbody Disc temperature inside sub radius |
| midplanepower | | Blackbody disc power law index inside sub radius |


-- Main.TimHarries - 11 Jan 2011