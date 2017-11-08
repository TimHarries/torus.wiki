%META:TOPICINFO{author="TimHarries" date="1272021870" format="1.1"
reprev="1.2" version="1.2"}% %META:TOPICPARENT{name="WebHome"}% This
page is for exchanging information regarding TORUS models of the
protostellar disc abundances computed at Michigan.

Below is an example data cube (1024 x 1024 x 51) of the J=1-\>0
transition of C18O calculated in LTE from the harries\_e0p01.dat file.
Distances are 10^10 cm and velocity is in km/s. There is no dust opacity
included in the model. The pixel values are intensity in
erg/s/cm^2/Hz/steradian. The disc is viewed at an inclination of 60
degrees.

I have also attached a vtk file (fogel.vtk.gz) which is a dump of the
AMR mesh with some quantities (temperature, density, abundance etc) that
can be used to check whether the mapping of your grid into TORUS has
been successful. Take a look.

VTK files can be plotted with the [VisIt Visualization
Tool](https://wci.llnl.gov/codes/visit/). You may also like to try
[paraview](http://www.paraview.org/).

\-- Main.TimHarries - 23 Apr 2010

  - [cube.fits.gz](%ATTACHURL%/cube.fits.gz): gzipped fits datacube

<!-- end list -->

  - [fogel.vtk.gz](%ATTACHURL%/fogel.vtk.gz): gzipped vtk file

%META:FILEATTACHMENT{name="fogel.vtk.gz" attr="" autoattached="1"
comment="gzipped vtk file" date="1272021776" path="fogel.vtk.gz"
size="2682066" user="Main.TimHarries" version="1"}%
%META:FILEATTACHMENT{name="cube.fits.gz" attr="" autoattached="1"
comment="gzipped fits datacube" date="1272016303" path="cube.fits.gz"
size="35580702" user="Main.TimHarries" version="1"}%
