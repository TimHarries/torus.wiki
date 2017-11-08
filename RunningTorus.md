%META:TOPICINFO{author="DavidAcreman" date="1450270055" format="1.1"
version="1.4"}% %META:TOPICPARENT{name="TorusUserManual"}%

## Running torus

The torus distribution contains a variety of data files such as model
atmospheres, grain refractive indices and stellar evolution tracks.
These are stored in the "data" subdirectory of the torus distribution.
In order for the code to access these the environment variables
**`TORUS_DATA`** must be set e.g. in csh and tcsh

`setenv TORUS_DATA /mypathtotorus/torus/data`

for bash and similar shells use

`export TORUS_DATA=/mypathtotorus/torus/data`

Once you have compiled the code you will have an executable called
`torus.xxx` where `xxx` is defined by your **`SYSTEM`** type (e.g.
**`torus.gfortran`**). In order to run the code you need to execute the
torus executable in a directory that contains a parameters (input) file.
For example if you have a directory /home/myusername/model then **`cd`**
into that directory and run torus:

`$ /my-path-to-torus/torus.xxx`

Torus will then run, and will look for a file called parameters.dat. If
you have called your parameters file something different (e.g.
**`mymodel.dat`**) then

`$ /my-path-to-torus/torus.xxx mymodel.dat`

will run torus on mymodel.dat

\-- Main.TimHarries - 24 Aug 2010
