%META:TOPICINFO{author="BenAmberySmith" date="1423239060" format="1.1"
version="1.2"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Generating and using restart dumps

Torus has the capability to write a restart dump, which is a file that
contains all the information on the AMR grid. This allows you to save
the results of a calculation to use again later on. For example if you
calculate level populations using the molecular physics module you can
use these results to generate a range of different synthetic
observations with subsequent runs. To tell Torus to write a restart dump
set `writegrid T` in the parameters file and set `outputfile` to the
name of the file to be written. If this option is selected then Torus
will write a restart dump after completing the physics calculations. To
tell Torus to use a restart dump set `readgrid T` in the parameters file
and set `inputfile` to the name of the dump file to be read. If this
option is selected then Torus will not set up the AMR grid but will use
the grid stored in the dump file.

Restart dumps are also written at other points, for example after
completing an iteration of the Lucy algorithm. This allows a calculation
to be restarted if it is interrupted part way through. These dump files
are produced even if `writegrid` is not set but they are used in the
same way as described above by setting `readgrid T` in the parameters
file.

If `supernovae T` is set, the dump time is automatically changed to 10E8
at the point of the first SN explosion. Therefore `tdump 10.E8` must be
specified if restarting from a point post-SN.

\-- Main.DavidAcreman - 20 Sep 2013
