%META:TOPICINFO{author="DavidAcreman" date="1383673763" format="1.1" version="1.15"}%
%META:TOPICPARENT{name="CodeDevelopment"}%
---++ Torus Files

This page lists the files in the Torus subversion repository.

Haworth - How about we give each module a status as part of the way we re-think the development of torus. I propose 4 classes:

Protected [P]: Being rolled out for active use or have no obvious reason to be modified. E.g. molecular_mod, which is being used by the Dobbs group. Don't develop without using a branch and discuss any plans for development with TJH or DMA first. 

Routine changes [R]: These modules routinely include small changes that should not affect the rest of the code too much. For example, amr_mod is used to add new geometries, inputs_modV2 is used to add new input parameters. 

Minor development: These modules are relatively stable,  but are still under development. E.g. hydrodynamics_mod and photoionAMR_mod.

Active development [A]: These modules are actively under development (and probably don't work). E.g. pdr_mod and xray_mod

For now I'll add some status's to the list below. Feel free to make changes or completely remove this system if it's no good.

Acreman - Could also give the module an "owner" i.e. who to ask before hacking it around. 

| *File Name* | Description | Status |
| Makefile | The makefile for torus containing cases for compilation on different systems/compilers | Routine changes (I'll be adding new systems soon, thaw) |
| TTauri_mod.f90 |  | |
| amr_mod.F90 | Multipurpose routine for allocating, initialising and splitting grid  | Routine changes |
| amr_utils_mod.f90 | | Protected|
| analytical_velocity_mod.f90 | |  |
| angularImage_mod.F90 | Module for generating Galactic plane survey l-b-v data cubes  | |
| angularImage_utils.F90 | Test case and parameters for angularImage_mod | |
| atom_mod.f90   | Routines for calculating atomic microphysics (collisional rates etc etc) | Protected |
| benchmarks | Directory containing files for running benchmark tests     | Protected |
| bhmie_mod.f90 | Routine for calculating Mie scattering cross-sections | Protected |
| blob_mod.f90 |  | |
| clump_mod.f90 |  | |
| cluster_class.f90 |  | |
| cmf_mod.F90 |  | |
| cmfgen_class.f90 |  | |
| constants_mod.f90 | Physical and numerical constants (normally cgs units) | Routine changes |
| createsvnversion.csh | Script for generating the subversion string printed when Torus starts | Protected |
| data  | Directory of data used by TORUS  (atmosphere models, grain refractive indices etc) | Protected |
| datacube_mod.F90  | Type and utilities for storing 3d data (2 spatial and 1 velocity axis) | Protected |
| density_mod.f90  | Functions returning analytical density at a given position for different geometries | |
| diffusion_mod.F90  | Solves the diffusion approximation for given boundary conditions | |
| dimensionality_mod.f90 | |  |
| disc_class.f90 |  | |
| disc_hydro_mod.f90 | Routines for solving vertical hydrostatic equilibrium in a circumstellar disc  | |
| discwind_class.f90 |  | |
| distortion_mod.f90 |  | |
| dust_mod.f90 | Routines for calculating dust opacities and wrappers for routines to deal with Mie scattering | |
| fillGridRayleigh.f90 | obsolete? | |
| fillGridThomson.f90 | obsolete? | |
| fillGridTio.f90 | obsolete? | |
| filter_set_class.f90 | Sets up classes of broadband filters to apply when calculating images | |
| fits_utils_mod.F90 | Fits file utilities for images and cubes |  |
| formal_solutions.F90 |  | |
| gas_opacity_mod.f90 |  | |
| gaussian_mod.f90 |  | |
| gridFromFitsFile.F90 |  module for setting up the grid from a fits file  | |
| gridFromFlash.F90 | module for setting up the grid from a flash dump  | |
| grid_mod.f90 |  | Protected |
| gridio_mod.f90 |  | Routine changes |
| gridtype_mod.f90 | Sets up the TYPE for the grid data structure | Routine changes |
| h21cm_mod.f90 | Atomic hydrogen 21cm routine |  |
| hyd_col_coeff.f90 |  | |
| hydrodynamics_mod.F90 | A hydrodynamics module using a flux-limited advection method | Minor development |
| image_mod.F90 | Routine for manipulating 2-d images, adding photons to images etc| Protected |
| image_utils_mod.f90 | | Protected |
| input_variables.f90 | Large set of global variables used to describe code function etc | Routine changes |
| inputs_mod.f90 | Routine for parsing the input parameters file | (out of date?) |
| inputs_modV2.f90 | Routine for parsing the input parameters file | Routine changes |
| integratePath.f90 |  | Protected |
| interferometry_mod.f90 | |  |
| ion_mod.f90 | Contains data and routines for ionic species microphysics | Minor changes (being updated with xray_mod) |
| isochrone_class.f90 |  | |
| isochrones |  | |
| jets_mod.f90 |  | |
| kind_mod.f90 |  | |
| luc_cir3d_class.f90 |  | |
| lucy_mod.F90 | Routines for computing radiative equilibrium using Lucy's 1999 algorithm | Protected |
| magField.f90 |  | |
| magnetic_mod.f90 |  | |
| makedepend | Perl script to parse source files and construct dependencies for Makefile | |
| math_mod.f90 |  | |
| math_mod2.f90 |  | |
| memory_mod.F90 |  | |
| messages_mod.f90 | Used for routines that output diagnostic information during run time | Protected |
| mieDistCrossSection_mod.f90 |  | |
| mieDistPhaseMatrix.f90 |  | |
| modelatom_mod.f90 |  | |
| molecular_mod.F90 | Routines for calculating relative molecule populations, line images and profiles | Protected |
| mpi_amr_mod.F90 | Code to allow domain decomposition of AMR grid across MPI threads | Minor development |
| mpi_global_mod.f90 | Set of routines and global variables for MPI status | Protected |
| nbody_mod.F90 | |  |
| octal_mod.f90 | Type and utilities to deal with individual octals and their data | Routine changes |
| ostar_mod.f90 |  | |
| outputs_mod.F90 | |   |
| parallel_mod.F90 |  | |
|pdr_mod.F90 | The main module for modelling of photodissociation regions | Active development |
|pdr_utils_mod.F90 | Contains many routines called by pdr_mod | Active development |
| phaseloop_mod.F90 | Code to calculate spectra (continuum and lines) via Monte Carlo RT | Protected |
| phasematrix_mod.f90 | Hold phase matrix data types and routines to apply them to photon Stokes intensities | Protected |
| phfit2.f90 | Routine to calculate photoionization cross-sections of different ionic species | Protected |
| photoionAMR_mod.F90 | Domain decomposed photoionization module | Minor development |
| photoion_mod.F90 | Photoionization module | Protected |
| photoion_utils_mod.F90 | Routines shared by photoion_mod.F90 and photoionAMR_mod.F90 | Minor development |
| photon_mod.f90 | Defines photon type and scattering of photons | Protected |
| physics_mod.F90 |  | Routine changes |
| qShep2D_mod.f90  |   | Protected |
| qShep3D_mod.f90 |   | Protected |
| random_mod.F90 |   |Protected|
| release | Directory for preparing public release |   |
| romanova_class.f90 |  | |
| scripts |  |  |
| sed_mod.f90 |   | |
| setupamr_mod.F90  |   |Routine changes|
| setuppdr_mod.F90  | Contains the initialization routines for pdr_mod  |Active  development|
| source_mod.f90 |  | Protected |
| spectrum_mod.f90 |  | |
| sph_data_class.f90 | Contains routines for reading in sph data files (ASCII & Matthew's dumps?) |Protected|
| starburst_mod.f90 |  |  |
| stateq_mod.F90 | Pure hydrogen statistical equilibrium using Sobolev approximation | |
| surface_mod.f90 | Routines to define stellar surface and emission (hot spots etc) | |
| test |  | |
| timedep_mod.F90 | |  |
| timing.f90 | Stuff for tuning code | |
| tools | Tools for manipulation of torus output (obsolete?) | |
| torusMainV2.F90 |  | Protected |
| torusMod.F90 | Torus module to allow Torus to be called from SPH code     | Protected |
| torus_version_mod.f90 | |  |
| units_mod.f90 |  | Minor development |
| unix_mod.F90 | System call definitions | |
| utilities |  | |
| utils_mod.f90 |  | |
| vector_mod.f90 | Utilities to treat vectors  | Protected |
| viscosity_mod.F90 | | |
| vtk_mod.F90 | Writes VTK format files | Routine changes |
| xray_mod.F90 | | Active development |
| zeus_data_class.f90 |  | |
| zlib_mod.F90 |  |  |

-- Main.DavidAcreman - 25 Sep 2008

%META:TOPICMOVED{by="DavidAcreman" date="1313580122" from="TorusWeb.TorusCvsFiles" to="TorusWeb.TorusFiles"}%
