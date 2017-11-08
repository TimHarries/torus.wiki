%META:TOPICINFO{author="DavidAcreman" date="1383671895" format="1.1"
version="1.4"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Torus Coding Guidelines

### Tips for adding new input parameters

  - Decide where your parameter should be read by inputs\_mod. There are
    subroutines which read parameters which relate to specific modules
    (e.g. readPhotoionPhysicsParameters for photoionisation parameters).
    If you read your parameter in the appropriate subroutine then Torus
    will give a warning if the parameter is provided but not used (e.g.
    a photoionisation-specific parameter is used in a molecular physics
    calculation). This makes it easier for users to set up parameters
    files as they can see which parameters are actually having an
    effect.

<!-- end list -->

  - Decide whether your parameter should be optional or required. If it
    is possible that Torus would do something unexpected or undesirable
    due to an inappropriate default then the parameter should be
    required. Conversely if there is a perfectly sensible default value
    then the parameter should be optional (with a sensible default).
    This avoids burdening inexperienced Torus users with setting a large
    number of required parameters and allows Torus to do something
    sensible without needed a very complicated parameters file.

<!-- end list -->

  - If your parameter interacts with other parameters then it would be
    helpful to add a check to make sure the parameters are being used
    appropriately (e.g. readMolecularPhysicsParameters checks that if
    restart is true then readgrid is also true).

<!-- end list -->

  - When you add the parameter to input\_variables you could add the
    protected attribute. This makes the variable read-only outside
    inputs\_mod and will prevent its value being unexpectedly or
    inadvertently changed elsewhere.

<!-- end list -->

  - When your change is committed to the repository your should add your
    new parameter to the appropriate section of the user guide so that
    other people can see what your parameter does and how to use it.

### Source code

Source code lines should fit within the 132 character limit of standard
free-format Fortran source code. This makes it easier to use Torus with
a range compilers without needing to add extra flags.

### Intent attributes

In general the intent attribute should be specified for subroutine
arguments because it makes sure the argument is used in the way that was
intended and it make it easier to understand what the subroutine does.
However there are a couple of things to be aware of when using the
intent attribute:

Subroutine arguments which are derived types should be declared
**`intent(inout)`** to avoid [this
problem](http://www.cs.rpi.edu/~szymansk/OOF90/bugs.html#2).

Pointers which are passed as subroutine arguments should not have an
intent attribute. Although pointers with intent are allowed in Fortran
2003 they are not allowed in Fortran 95 (see [Metcalf and
Reid](http://books.google.com/books?id=TShwUQ_juKIC) p78). To avoid
problems with changing to different compilers we should not use this
until Fotran 2003 is more widely adopted.

### MPI

When using MPI you should use `USE mpi` rather than `include 'mpif.h'`.
The use statement provides compile time checks on subroutine argument
lists which do not happen with the include statement.

\-- Main.DavidAcreman - 19 May 2009
