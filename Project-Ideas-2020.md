<img src="https://developers.google.com/open-source/gsoc/images/gsoc2016-sun-373x373.png" title="Google Summer of Code 2017" alt="Google Summer of Code 2020" align="right"/>
A list of projects ideas for [[Google Summer of Code 2020|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Molecular volume and surface analysis
2. ???

**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [developer Google group](https://developers.mdanalysis.org).

You can find the list of all available mentors for MDAnalysis [here](https://github.com/MDAnalysis/mdanalysis/wiki/Google-Summer-Of-Code#available-mentors).

------

## Project 1: Molecular volume and surface analysis

Implement an analysis class that calculates the molecular volume and area for an atomgroup as a function of time. See issue [#2439](https://github.com/MDAnalysis/mdanalysis/issues/2439).

[FreeSASA](http://freesasa.github.io/) comes under MIT license and has a C core and python bindings:
* C-library: https://github.com/mittinatten/freesasa
* Python bindings: https://github.com/freesasa/freesasa-python

> By default Lee & Richards' algorithm is used, but Shrake & Rupley's is also available.

Simon Mitternacht (2016) FreeSASA: An open source C library for solvent accessible surface area calculation. F1000Research 5:189 (doi: [10.12688/f1000research.7931.1](https://doi.org/10.12688/f1000research.7931.1))

Todo:
1. evaluate freesasa if it is suitable; look at alternatives (e.g. MDTraj implements [Shake-Rupley](http://mdtraj.org/1.9.3/api/generated/mdtraj.shrake_rupley.html#mdtraj.shrake_rupley))
2. figure out the above can be installed as pip and conda package, if necessary create the packages
3. create test case (use existing files in MDA and run external implementation for reference)
4. integrate analysis module into MDAnalysis with tests
5. benchmark performance


## Project 2: ...

