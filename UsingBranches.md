%META:TOPICINFO{author="DavidAcreman" date="1508921361" format="1.1"
version="1.17"}% %META:TOPICPARENT{name="CodeDevelopment"}%

## Using Subversion Branches

When developing changes to the code you should set up a branch so that
you can commit changes to the repository without affecting trunk (which
could break Torus for other people). When the change is ready it can be
tested and merged into the main line of development (the trunk). This
page describes how to set up a branch and how to merge changes from a
branch into the trunk. More information on branches can be found in the
[subversion
book](http://svnbook.red-bean.com/en/1.6/svn.branchmerge.html).

### Setting up the branch

You can create a new branch by copying the trunk e.g.

`svn copy --parents !https://repository.astro.ex.ac.uk/torus/trunk/torus
!https://repository.astro.ex.ac.uk/torus/branches/acreman_test/torus`

and then check out your new branch

`svn co !https://repository.astro.ex.ac.uk/torus/branches/acreman_test`

You should always put your branch into the branches directory and start
the name of the branch with your own name so that it is clear who the
branch belongs to. Your branch should now show up in the list of
branches if you run run the command

`svn list !https://repository.astro.ex.ac.uk/torus/branches`

Alternatively if you already have a local working copy which you would
like to put into the repository as a branch then run an `svn copy`
command on the directory which contains your working copy e.g.

`svn copy torus
!https://repository.astro.ex.ac.uk/torus/branches/acreman_test/torus`

The command above copies the local working copy of torus into the
`branches` directory in the repository. Remember to
[switch](http://svnbook.red-bean.com/en/1.6/svn.ref.svn.c.switch.html)
your local working copy onto your branch, otherwise you'll still have a
working copy of the trunk.

### Keeping your branch up to date

When changes are made to the torus trunk you can incorporate these into
your branch, so that you can more easily merge the branch back to the
trunk in future. To do this change directory into a local working copy
of your branch and run the command

`svn merge ^/trunk/torus`

(N.B. this uses the caret syntax which was introduced in subversion 1.6
so won't work with older versions of subversion).

You will now have the updates from the trunk included as local
modifications to your branch. When you are happy that the updates are OK
(e.g. there are no merge conflicts) then you can commit the updates to
your branch using `svn commit`.

### Merging your branch into the trunk

First make sure your branch is up to date with changes from the trunk
and commit any outstanding changes to your branch. Next check out a
working copy of the trunk and change into the `torus` directory. Now you
can merge changes from your branch into the trunk

`svn merge --reintegrate ^/branches/acreman_test/torus`

Test the merged version and commit to the trunk with `svn commit`.

### Keeping your branch after reintegration

If you want to keep using the branch, do a record-only merge from the
trunk to your branch using the `--record-only` option. Go into a working
copy of the branch and use

`svn merge --record-only -c XXXX ^/trunk/torus`

where `XXXX` is the revision number which reintegrated the branch into
the trunk. Then commit to the branch with `svn commit`.

Alternatively, delete and recreate the branch.

### Testing a branch or working copy

The script which runs the test suite can be used to test a branch or a
working copy of the code. The script is in the repository at
`benchmarks/scripts/run_torus_test.sh`. To test a working copy use the
`-w` flag e.g.

`run_torus_test.sh -w /home/acreman/acreman_test`

To test a branch use the `-b` flag and specify the svn path to the
branch
    e.g.

    run_torus_test.sh -p https://repository.astro.ex.ac.uk/torus/branches/acreman_test

The script runs a number of test cases for OpenMP, MPI and hybrid
configurations. This will take several hours to complete but you should
run the tests before committing changes to the trunk.

The script assumes you have the gfortran compiler available and that
mpif90 can be used to build MPI code using gfortran as the back-end
compiler. The script is set up to run on post-zen at Exeter and you may
need to modify the paths to run on a different machine.

### Deleting a branch

Once the branch has been merged back into the trunk you may want to
delete the branch if it is no longer required. This can be done with an
`svn delete` command e.g.

`svn delete
!https://repository.astro.ex.ac.uk/torus/branches/acreman_test`

\-- Main.DavidAcreman - 16 Oct 2008

%META:TOPICMOVED{by="DavidAcreman" date="1313580058"
from="TorusWeb.UsingCvsBranches" to="TorusWeb.UsingBranches"}%
