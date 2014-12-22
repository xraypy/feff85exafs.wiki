# Feff85exafs: open source theoretical standards for EXAFS analysis

This is the feff85exafs wiki.  Here we document the development of feff85exafs.

The content of this wiki mostly addresses the [BruceDev](https://github.com/xraypy/feff85exafs/tree/BruceDev) branch of [feff85exafs](https://github.com/xraypy/feff85exafs).

For documentation about Feff8 itself, here is [a link to the document](http://feffproject.org/feff/Docs/feff8/feff84/feff84.pdf) (PDF) from the [Feff Project Website](http://feffproject.org/feffproject-feff.html).

To build feff85exafs, go to the `src/` folder and do

```
~> scons
~> sudo scons install
```


* [Goals of the feff85exafs project](Goals-of-the-feff85exafs-project)
* [Software dependencies required to build feff85exafs](Dependencies)
* [The build system](The-build-system)
* [The unit testing system](Unit-testing)
* [Input/output](IO)
* [The stand-alone potentials calculator](POT-XSPH)
* [The path finder](Pathfinder)
* [The stand-along path calculator](GEMFMT)


For more information about implementations for individual programming languages, see the individual README files :

* [Fortran](https://github.com/xraypy/feff85exafs/tree/BruceDev/wrappers/fortran)
* [C](https://github.com/xraypy/feff85exafs/tree/BruceDev/wrappers/C)
* [python](https://github.com/xraypy/feff85exafs/tree/BruceDev/wrappers/python)
* [perl](https://github.com/xraypy/feff85exafs/tree/BruceDev/wrappers/perl)
