# Development Plan for 2015

Now that we have successfully re-factored GENFMT and FF2X to make a callable, stand-alone version of GENFMT for use by analysis programs, it is time to make a plan for finishing the job of preparing feff85exafs for future use.

It would be useful to make GitHub milestones for everything on this list.

The following are chores of vastly different sizes.

They are presented, more or less, in the order of priority.

1. Re-factor `POT` and `XSPH` into a stand-alone potentials calculator with a C interface that can be used for language wrappers.

1. Rationalize the structure of the intermediate files that are used to pass information between the portions of the code.  A well-defined, fully documented, single JSON file that all the different bits read to and write from would be a vast improvement on the current mess of tiny, arbitrarily structured files.

1. Modify the stand-alone `RDINP` program to write to newly defined JSON file.  Provide a library with a C wrapper for converting between the JSON and a `feff.inp`.  These are required for backwards compatibility.  The "official" policy should be to encourage software authors to interact with the JSON file and to never use the `feff.inp` file.

1. Write `feffNNNN.dat` and others as XDI.

1. HDF5 output options for phases.  That is, an option to store one or more phase calculations in an HDF5 file.  This will require incorporating Fortran HDF5 support into the build system.

1. Stand-alone, callable `pathfinder` library with a C wrapper.  This would use the newly defined JSON file.  That said, the Fortran pathfinder is a dead-end.  It is missing essential features, all of which would be a challenge to implement in Fortran.  Software authors should be encourage to implement a more feature-full pathfinder (i.e. [fuzzy degeneracy](http://bruceravel.github.io/demeter/dpg/feff/pathfinder.html#fuzzydegeneracy) and memory of degenerate geometries) in their native language.

1. The build system needs extensive testing on different platforms and with different compilers.

1. Solicit more wrappers.  What language are popular packages written in?  Viper?  WinXAS?  etc

