# Development Plan for 2015

Now that we have successfully re-factored GENFMT and FF2X to make a callable, stand-alone version of GENFMT for use by analysis programs, it is time to make a plan for finishing the job.

It would be useful to make GitHub issues for everything on this list.

The following are chores of vastly different sizes.

## I/O

1. Stand-alone Fortran program to do RDINP and output the JSON files that will be the interaction format.

1. Settle on what needs to be in the JSON files so that can be documented and implemented in other languages.  Can anything be done to reduce the number of intermediate file?  Can all of the information be dumped into a single JSON file?

1. XDI output option in place of `feffNNNN.dat` files and possibly others

## Stand-alone potentials

1. Re-factor POT and XSPH into a stand-alone potentials calculator

1. HDF5 output options for phases.  That is, an option to store one or more phase calculations in an HDF5 file.

## Stand-alone pathfinder

The pathfinder should be made into a stand-alone, callable library -- using the intermediate JSON files.  That said, the Fortran pathfinder is a dead-end.  It is missing essential features, none of which I want to implement in Fortran.

## Build system

1. The build system needs extensive testing on different platforms and with different compilers.

1. Incorporate HDF5 Fortran library into build system.

1. Solicit more wrappers.  What language are the popular packages written in?  Viper?  Michalowicz's stuff?  WinXAS?  etc

