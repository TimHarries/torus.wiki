%META:TOPICINFO{author="DavidAcreman" date="1422542178" format="1.1"
version="1.3"}% %META:TOPICPARENT{name="WebHome"}%

## Torus GUI

A graphical interface for Torus was written by Sam Morrell as part of a
summer vacation project in 2013. Attached to this wiki page are a manual
and a Mac app bundle from Sam's project.

The source code can be found in the Torus svn repository in the `gui`
directory. The build requires Qt and qwt libraries. Version 6.1 of qwt
works but version 5.2 does not.

To build and run the GUI on zen-viz:

1.  cd to the gui directory in the torus source code
2.  Run `qmake` (this generates a make file)
3.  Then run `make` (this actually builds the code)
4.  Run the executable file called `Parametor`

\-- Main.DavidAcreman - 07 Jan 2014

%META:FILEATTACHMENT{name="parametor-manual.pdf" attr=""
autoattached="1" comment="Manual for the %22parameter%22 Torus GUI"
date="1389108234" path="parametor-manual.pdf" size="381342"
user="Main.DavidAcreman" version="1"}%
%META:FILEATTACHMENT{name="Parametor.app.zip" attr="" autoattached="1"
comment="" date="1389108449" path="Parametor.app.zip" size="10872672"
user="Main.DavidAcreman" version="1"}%
