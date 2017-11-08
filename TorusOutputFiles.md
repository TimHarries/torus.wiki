%META:TOPICINFO{author="TimHarries" date="1282639998" format="1.1"
version="1.2"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Torus output files

Torus produces many binary and ascii output files. Some of these are
useful for diagnostic purposes while others contain science results.
This section contains details of the most useful Torus output files:

  - **`tune.dat`** This file contains timing information on the current
    model. Some of the time-consuming parts of torus have timing code,
    which allows the user to monitor the time the code takes to run. The
    total execution time for the code is always given at the end of the
    file.

<!-- end list -->

  - **`lucy_tmp_grid.dat`** This is a torus grid dump that is written at
    the end of every Lucy iteration and is there in case of a code or
    computer failure means that a warm start of the code is required.

<!-- end list -->

  - **`rho.vtk`** This visualization file shows the original AMR
    splitting, density and temperature distribution for the particular
    geometry under consideration.

<!-- end list -->

  - **`grid_info.dat`** Lists basic AMR grid information such as the
    linear size of the smallest and largest cells, the number of cells,
    the geometry used etc

\-- Main.TimHarries - 23 Aug 2010
