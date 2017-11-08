%META:TOPICINFO{author="TimHarries" date="1278357539" format="1.1"
version="1.8"}% %META:TOPICPARENT{name="WebHome"}% I thought I'd write
this to give myself a tangible list of things that I need to do that
people can see (and add to if they're feeling mischievous and/or
malevolent).

In no particular order (although they should be?):

  - **Make small tweaks to molecular\_mod**
      - Write documentation for molecular\_mod - will be ongoing.
        Updates here and in source code.

\<strike\>

  - **Write-up molcluster splitting**
      - Next on the list. Dave Acreman is working on part of this and I
        will be working on this for the next few days (from 16/10)
  - **Run final molcluster model with final version of gridio.**
      - I anticipate that this will require a small amount of work to
        get it to run on Zen.

<!-- end list -->

  - **Final Thesis Plan**
  -  **Write Thesis**
      - Good idea. Did I write this? \[No\! Thanks Tim\] Not sure, but I
        could have a number of words done by say... December 1st. Is
        5000 words (of first draft quality) reasonable/excessive/weak?
        They should ideally be something that can be edited to go into a
        paper so I guess a bit of introduction and a lot of TORUS
        methodology.
      - Perhaps I will write my thesis on the wiki. It will be the first
        (openly acknowledged) collaboratively written thesis. Thanks
        guys...

<!-- end list -->

  -  Check and correct any problem with IRAS04158 mass - DONE (10/10/08)
      - Solution: Split shakara and iras04158 geometries now that mdisc
        is used (Tim has changed this recently). Rho0 seems to be
        calculated in units of Msol/Au^3? Conversion done elsewhere?
      - Re-derived Mdisc-rho0 relationship. Oops. Oh well, it'll be
        useful to put in my thesis. Functionalised this to reduce number
        of code lines.

<!-- end list -->

  - Test lucy\_mod with Intel MKL - DONE (13/10/08)
      - Should be quick. Everything is linked already - it was quick.
        I've added in USEMKL preprocessing directives in lucy\_mod and
        the necessary support in the Makefile. Only works on my comp at
        the mo. Maybe Dave can show me how to implement it on Zen?
  - Test lucy\_mod with exp interpolation - Decided against this.
    Decided it was better to take advantage of linearly spaced frequency
    points (log space) reduce the number of exponential calls. Works
    well - speed increased by ~?? % on benchmark runs.
      - Test program written - decided it was pointless using exp(x) ~=
        1/(x + x^2/2) because we are rarely in this regime.
      - Removed loads of calls to locate.

<!-- end list -->

  - Commit current work + benchmark test - DONE (15/10/08) by the time
    everything worked

<!-- end list -->

  - Make small tweaks to molecular\_mod - DONE
      - I've noticed from the benchmark that write(**,**) need to be
        changed because output is ugly.
      - I've noticed that the 2D case is currently broken. Small fix to
        vtk\_mod or dumpresults required? - Fixed (dumpresults)
      - 3D case fixed - it was trying to find velocities outside the
        grid because they weren't explicitly covered by the top inoctal

\</strike\>

\-- Main.DavidRundle - 08 Oct 2008
