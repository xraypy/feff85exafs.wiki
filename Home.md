# Feff85exafs: open source theoretical standards for EXAFS analysis

This is the feff85exafs wiki.  Here we document the development of feff85exafs.

For documentation about Feff8 itself, here is [a link to the document](http://feffproject.org/feff/Docs/feff8/feff84/feff84.pdf) (PDF) from the [Feff Project Website](http://feffproject.org/feffproject-feff.html).

To build and test feff85exafs, simply do

```
~> scons
~> LD_LIBRARY_PATH='wrappers/python:src/GENFMT' && nosetests --verbosity=3
~> sudo scons install
```

in the top folder.

* [Goals of the feff85exafs project](Goals-of-the-feff85exafs-project)
* [Development plan for 2015](Plan)
* [Software dependencies required to build feff85exafs](Dependencies)
* [The build system](The-build-system)
* [Building on Windows](Build-windows)
* [The unit testing system](Unit-testing)
* [Input/output](IO)
* [The stand-alone potentials calculator](POT-XSPH)
* [The path finder](Pathfinder)
* [The stand-along path calculator](GEMFMT)


For more information about implementations for individual programming languages, see the individual README files :

* [Fortran](https://github.com/xraypy/feff85exafs/tree/master/wrappers/fortran)
* [C](https://github.com/xraypy/feff85exafs/tree/master/wrappers/C)
* [python_ctypes](https://github.com/xraypy/feff85exafs/tree/master/wrappers/python_ctypes) (Matt's much more sensible ctypes-based wrapper)
* [python](https://github.com/xraypy/feff85exafs/tree/master/wrappers/python) (Bruce's stab at a SWIG-based wrapper)
* [perl](https://github.com/xraypy/feff85exafs/tree/master/wrappers/perl)
