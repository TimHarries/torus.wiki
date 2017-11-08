%META:TOPICINFO{author="ThomasHaworth" date="1307639776" format="1.1" version="1.85"}%
%META:TOPICPARENT{name="TorusUserManual"}%
---+ Radiation Hydrodynamics

Radiation hydrodynamics models combine the domain decomposed photoionization and hydrodynamics routines in torus to perform simulations where the evolution of the radiation field and material dynamics are not independent. 

The algorithm that torus uses performs an initial radiative transfer calculation to give the starting state of the grid. It then performs sequential hydrodynamics and radiative transfer steps.

To run a radiation hydrodynamics model, the following needs to be included in your parameters file:
<verbatim>
radiationhydro T
hydrodynamics T
splitovermpi T
photoionphysics T
</verbatim>

Radiation hydrodynamics models are domain decomposed and thus require the same number of processors as specified in [[PhotoionizationModels][Running photoionization models]]. It is also possible to scale up the number of processors used by running a hybrid MPI/openMP model. This requires one node for each of the processors that would normally be required. For example, a 3D job using 9 processors will now require 9 nodes and a 3D model using 65 processors will now require 65 nodes(!). In hybrid mode, the initial processors use one thread on the node and the rest contribute to the openMP part of the calculation. To run in hybrid mode just compile with ==openMP=yes==, you will also need to modify your jobfile - contact your system administrator for help with this.  

-- Main.ThomasHaworth - 09 Jun 2011

%META:FILEATTACHMENT{name="wDiffuse.png" attr="" autoattached="1" comment="" date="1297764435" path="wDiffuse.png" size="33732" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_Density.tif" attr="" autoattached="1" comment="" date="1284903904" path="KH_Density.tif" size="1688414" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0009.png" attr="" autoattached="1" comment="" date="1297265899" path="visit0009.png" size="39131" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="oldrho.jpg" attr="" autoattached="1" comment="" date="1287249655" path="oldrho.jpg" size="212857" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="nd10.png" attr="" autoattached="1" comment="" date="1297870775" path="nd10.png" size="35850" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="velocity_mag.pdf" attr="" autoattached="1" comment="Velocity magnitud in Taylor-Sedov blast wave - highlights instability in post-shock region" date="1283269788" path="velocity_mag.pdf" size="80221" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="shortIfront.mpeg" attr="" autoattached="1" comment="" date="1290510041" path="shortIfront.mpeg" size="6724452" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RT_RHO.jpg" attr="" autoattached="1" comment="" date="1287393196" path="RT_RHO.jpg" size="107129" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod2DMovie.mpeg" attr="" autoattached="1" comment="" date="1287671629" path="sod2DMovie.mpeg" size="35799126" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhofixedhd.mpeg" attr="" autoattached="1" comment="" date="1287394271" path="rhofixedhd.mpeg" size="19870081" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KHRHO.jpg" attr="" autoattached="1" comment="" date="1287245932" path="KHRHO.jpg" size="144260" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovPressure.jpg" attr="" autoattached="1" comment="" date="1288870317" path="FSedovPressure.jpg" size="19504" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="SedovVel.tif" attr="" autoattached="1" comment="Hi-res hydro velocity, sedov blast wave (not working)" date="1283456779" path="SedovVel.tif" size="1690186" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Sod_Shock.ps" attr="" autoattached="1" comment="Sod shock tube test: torus vs analytical" date="1283369724" path="Sod_Shock.ps" size="22197" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Bisbas.png" attr="" autoattached="1" comment="" date="1294395115" path="Bisbas.png" size="76105" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_Rho2.jpg" attr="" autoattached="1" comment="" date="1286812858" path="KH_Rho2.jpg" size="211868" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="movie_nD.mpeg" attr="" autoattached="1" comment="Movie without the diffuse field" date="1301996870" path="movie_nD.mpeg" size="2064142" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod_rho.ps" attr="" autoattached="1" comment="" date="1287246501" path="sod_rho.ps" size="21247" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="d5.png" attr="" autoattached="1" comment="" date="1297870793" path="d5.png" size="36040" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod_rho.jpg" attr="" autoattached="1" comment="" date="1287247200" path="sod_rho.jpg" size="30032" user="Main.ThomasHaworth" version="2"}%
%META:FILEATTACHMENT{name="10fps.avi" attr="" autoattached="1" comment="" date="1285435528" path="10fps.avi" size="1214410" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovPressure_150x150_p1.jpg" attr="" autoattached="1" comment="" date="1287479713" path="sedovPressure_150x150_p1.jpg" size="72325" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="SodSystem.jpg" attr="" autoattached="1" comment="" date="1283460070" path="SodSystem.jpg" size="32774" user="Main.ThomasHaworth" version="2"}%
%META:FILEATTACHMENT{name="sedovP0p04_150x150_p1.jpg" attr="" autoattached="1" comment="" date="1287418626" path="sedovP0p04_150x150_p1.jpg" size="73142" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Rho.pdf" attr="" autoattached="1" comment="Current Taylor-Sedov blast wave density evolution" date="1283269693" path="Rho.pdf" size="330628" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="HYDROVELMAG.mpeg" attr="" autoattached="1" comment="" date="1287574725" path="HYDROVELMAG.mpeg" size="8748506" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="noDiffuse.png" attr="" autoattached="1" comment="" date="1297764465" path="noDiffuse.png" size="32687" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="movie_wD.mpeg" attr="" autoattached="1" comment="" date="1301996906" path="movie_wD.mpeg" size="1887673" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoWD5.png" attr="" autoattached="1" comment="" date="1297869256" path="rhoWD5.png" size="36423" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoEMovie.mpeg" attr="" autoattached="1" comment="" date="1287325174" path="rhoEMovie.mpeg" size="15370778" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="oldrhoe.jpg" attr="" autoattached="1" comment="" date="1287249312" path="oldrhoe.jpg" size="362695" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_Instability.mpeg" attr="" autoattached="1" comment="" date="1284904521" path="KH_Instability.mpeg" size="3098876" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KHRHOE.jpg" attr="" autoattached="1" comment="" date="1287245976" path="KHRHOE.jpg" size="108922" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_Density.jpg" attr="" autoattached="1" comment="" date="1284904285" path="KH_Density.jpg" size="83620" user="Main.ThomasHaworth" version="2"}%
%META:FILEATTACHMENT{name="nd5.png" attr="" autoattached="1" comment="" date="1297870755" path="nd5.png" size="36431" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovU0p04.jpg" attr="" autoattached="1" comment="" date="1287418675" path="sedovU0p04.jpg" size="165793" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoMovie.mpeg" attr="" autoattached="1" comment="" date="1287325154" path="rhoMovie.mpeg" size="17909616" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0000.jpg" attr="" autoattached="1" comment="" date="1288433358" path="visit0000.jpg" size="604818" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="hii_test_temperature.jpg" attr="" autoattached="1" comment="Temperature" date="1288690946" path="hii_test_temperature.jpg" size="37253" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_Rho.jpg" attr="" autoattached="1" comment="" date="1285413611" path="KH_Rho.jpg" size="117297" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoefixed.mpeg" attr="" autoattached="1" comment="" date="1287393880" path="rhoefixed.mpeg" size="13295925" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoWD10.png" attr="" autoattached="1" comment="" date="1297869273" path="rhoWD10.png" size="36376" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="newSodScript.sh" attr="" autoattached="1" comment="" date="1302267116" path="newSodScript.sh" size="268" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sod_shock.avi" attr="" autoattached="1" comment="" date="1283370373" path="sod_shock.avi" size="3292592" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoND10.png" attr="" autoattached="1" comment="" date="1297869239" path="rhoND10.png" size="36476" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0311.png" attr="" autoattached="1" comment="" date="1294395097" path="visit0311.png" size="40076" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="fixedrhoIII.mpeg" attr="" autoattached="1" comment="" date="1287486587" path="fixedrhoIII.mpeg" size="13996689" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="5kyr.png" attr="" autoattached="1" comment="" date="1297329549" path="5kyr.png" size="39568" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovRho0p04.jpg" attr="" autoattached="1" comment="" date="1287418657" path="sedovRho0p04.jpg" size="143390" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovRho_150x150_p1.jpg" attr="" autoattached="1" comment="" date="1287479694" path="sedovRho_150x150_p1.jpg" size="76154" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhofixed.mpeg" attr="" autoattached="1" comment="" date="1287394242" path="rhofixed.mpeg" size="15904495" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="SedovVel.jpg" attr="" autoattached="1" comment="" date="1283456884" path="SedovVel.jpg" size="189674" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="bonnorGravHydro.jpg" attr="" autoattached="1" comment="" date="1291994733" path="bonnorGravHydro.jpg" size="44383" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovRho.jpg" attr="" autoattached="1" comment="" date="1288870290" path="FSedovRho.jpg" size="20442" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovVelocity_150x150_p1.jpg" attr="" autoattached="1" comment="" date="1287479733" path="sedovVelocity_150x150_p1.jpg" size="92936" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="movie.mpeg" attr="" autoattached="1" comment="" date="1293880934" path="movie.mpeg" size="5104238" user="Main.ThomasHaworth" version="2"}%
%META:FILEATTACHMENT{name="hii_test_hi.jpg" attr="" autoattached="1" comment="HI fraction" date="1288690975" path="hii_test_hi.jpg" size="31152" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="BigMovie.mpeg" attr="" autoattached="1" comment="" date="1294351780" path="BigMovie.mpeg" size="13379606" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KH_RhoE.jpg" attr="" autoattached="1" comment="" date="1285413759" path="KH_RhoE.jpg" size="109528" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RT_Rho.mpeg" attr="" autoattached="1" comment="" date="1287393218" path="RT_Rho.mpeg" size="3866588" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="RT_Rho.jpg" attr="" autoattached="1" comment="" date="1286811428" path="RT_Rho.jpg" size="293868" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="visit0030.png" attr="" autoattached="1" comment="" date="1300896174" path="visit0030.png" size="43066" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="Rho.mpeg" attr="" autoattached="1" comment="" date="1286819705" path="Rho.mpeg" size="71223757" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="BonnorStable.png" attr="" autoattached="1" comment="" date="1293201564" path="BonnorStable.png" size="12409" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="SodShock.jpg" attr="" autoattached="1" comment="" date="1283370080" path="SodShock.jpg" size="22041" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rayleigh_rho.mpeg" attr="" autoattached="1" comment="" date="1286812052" path="rayleigh_rho.mpeg" size="25239574" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="KHFixedScale.mpeg" attr="" autoattached="1" comment="" date="1289213427" path="KHFixedScale.mpeg" size="47489950" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="BES.png" attr="" autoattached="1" comment="" date="1294396172" path="BES.png" size="145396" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sodMovie.p" attr="" autoattached="1" comment="" date="1302267139" path="sodMovie.p" size="185" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovP0p04_150x150_p1-1.jpg" attr="" autoattached="1" comment="" date="1287419550" path="sedovP0p04_150x150_p1-1.jpg" size="73356" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="d10.png" attr="" autoattached="1" comment="" date="1297870810" path="d10.png" size="36280" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="sedovRho0p04.pdf" attr="" autoattached="1" comment="" date="1287418491" path="sedovRho0p04.pdf" size="21458" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="rhoND5.png" attr="" autoattached="1" comment="" date="1297869219" path="rhoND5.png" size="37196" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="FSedovVelocity.jpg" attr="" autoattached="1" comment="" date="1288870344" path="FSedovVelocity.jpg" size="24354" user="Main.ThomasHaworth" version="1"}%
%META:FILEATTACHMENT{name="hii_test_hydrovelmag.jpg" attr="" autoattached="1" comment="Hydrovelocity Magnitude" date="1288691002" path="hii_test_hydrovelmag.jpg" size="47038" user="Main.ThomasHaworth" version="1"}%
