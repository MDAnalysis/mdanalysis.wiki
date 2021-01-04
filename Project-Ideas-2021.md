<img src="https://developers.google.com/open-source/gsoc/images/gsoc2016-sun-373x373.png" title="Google Summer of Code 2021" alt="Google Summer of Code 2021" align="right"/>

### Important Note:

The MDAnalysis organisation has not yet formally decided if and in what capacity it will apply for GSOC this year. This page currently serves as an area for us to put together some ideas about what GSOC projects could be done this year.

<i>To prospective applicants:</i> if you are interested in taking part, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel). Given this year's changes to the GSOC program structure, letting us know of your intentions to apply and getting acquainted with the project early will be very helpful.

<i>To prospective mentors:</i> MDAnalysis welcomes new mentors, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel) if you are interested in taking part.

# Overview

A list of projects ideas for [[Google Summer of Code 2021|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Molecular volume and surface analysis
2. AtomGroupGroup and Rings
3. Generalisation of groups
4. Cythonisation of AtomGroup
5. Extend MDAnalysis interoperability


**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [developer Google group](https://groups.google.com/forum/#!forum/mdnalysis-devel).

You can find the list of all available mentors for MDAnalysis [here](https://github.com/MDAnalysis/mdanalysis/wiki/Google-Summer-Of-Code#available-mentors).

------
# Project summary

See below for long descriptions. The difficulty is a somewhat subjective ranking, where "easy" means that we know pretty much what needs to be done, "medium" requires some additional research into best solutions as part of the project, and "challenging" is high risk/high reward where we think a solution exists but we will have to work with the student to find it and implement it.

| project | name                                                                                                                                                      | difficulty | description                                                                                    | skills                      | mentors                                |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------------------------------------------------------------------------------------------|-----------------------------|----------------------------------------|
| 1       | [Molecular volume and surface analysis](https://github.com/MDAnalysis/mdanalysis/wiki/Project-Ideas-2020#project-1-molecular-volume-and-surface-analysis) | easy       | use an existing package for molecular surface area calculations to build a new analysis module | Python, MDAnalysis.analysis | @orbeckst, @IAlibay, @richardjgowers   |
| 2       | [AtomGroupGroup and Rings](https://github.com/MDAnalysis/mdanalysis/wiki/Project-Ideas-2020#project-2-atomgroupgroup-and-rings)                           | medium     | Write analysis module for pi stacking analysis                                                 | Python                      | @richardjgowers, @micaela-matta, @IAlibay        |
| 3       | [Generalise Groups](https://github.com/MDAnalysis/mdanalysis/wiki/Project-Ideas-2020#project-3-generalise-groups)                                         | medium     | Generalise concept of groups                                                                   | Python                      | @richardjgowers, @lilyminium, @fiona-naughton (?) |
| 4       | [Cythonisation of AtomGroup](https://github.com/MDAnalysis/mdanalysis/wiki/Project-Ideas-2020#project-4-cythonise-atomgroup)                              | easy      | Cythonise AtomGroup for use with C/++                                                          | Python, Cython, C/++        | @richardjgowers, @hmacdope, @lilyminium (maybe)|
| 5       | [Extend MDAnalysis Interoperability](https://github.com/MDAnalysis/mdanalysis/wiki/Project-Ideas-2020#project-5-extend-interoperability)                  | medium     | Extend converters module to other relevant packages                                            | Python                      | @lilyminium, @IAlibay  |
# Project descriptions
## Project 1: Molecular volume and surface analysis

It is often necessary to measure volume and surface area of a biomolecule or parts of it over a MD trajectory. MDAnalysis is currently lacking this important functionality. In this project you will implement an analysis class that calculates the molecular volume and area for an atomgroup as a function of time. See issue [#2439](https://github.com/MDAnalysis/mdanalysis/issues/2439).

The [FreeSASA](http://freesasa.github.io/) library appears to be a suitable tool to integrate into MDAnalysis. It comes under MIT license and has a C core and python bindings:
* C-library: https://github.com/mittinatten/freesasa
* Python bindings: https://github.com/freesasa/freesasa-python

> By default Lee & Richards' algorithm is used, but Shrake & Rupley's is also available.

Simon Mitternacht (2016) FreeSASA: An open source C library for solvent accessible surface area calculation. F1000Research 5:189 (doi: [10.12688/f1000research.7931.1](https://doi.org/10.12688/f1000research.7931.1))

### Objectives

For this project you would

1. figure out if [freesasa](https://github.com/mittinatten/freesasa) and  [freesasa-python](https://github.com/freesasa/freesasa-python) can be installed as pip and conda package; if necessary create the conda packages (on conda-forge)
2. create test cases (use existing files in MDA and run external implementation for reference)
3. create a analysis module `MDAnalysis.analysis.sasa` using the [MDAnalysis.analysis.base.AnalysisBase](https://www.mdanalysis.org/docs/documentation_pages/analysis/base.html) framework.
4. benchmark performance

As a stretch goal and depending on the performance we might also want to implement a parallel version of the analysis class in [PMDA](https://www.mdanalysis.org/pmda/), which is easy once we have a standard MDAnalysis analysis class.

### Mentors
- @richardjgowers
- @IAlibay
- @orbeckst

## Project 2: AtomGroupGroup and Rings

It is common to want to consider a group of atoms as a single site/particle, for example defining the position of a water molecule (or a larger solvent) as its center of mass. 
It then follows that it is useful to consider many such groupings as an array of quasi-particles, leading to something like an AtomGroup-Group or BeadGroup.

For systems with aromatic rings (eg benzene like structures), these rings can be defined as a position (ie the center of the ring) but also a vector representing the direction they are facing.
This could be implemented as a special case of `AtomGroupGroup` which also defines a directionality.

This project would implement
- Implementing a class to represent this array of grouped atoms
- Implementing a RingClass, which is the special case of the array of grouped atoms
- Implementing ring finding functions to quickly define these groups
- Basic RingGroup based analysis, eg angle between rings, pi-stacking identification.

### Related issues:
- https://github.com/MDAnalysis/mdanalysis/issues/1861
- https://github.com/MDAnalysis/mdanalysis/issues/2188

### Relevant skills

- Python
- Graph theory (eg the networkx package)

### Mentors

- @richardjgowers
- @micaela-matta
- @IAlibay

## Project 3: Generalise Groups

Generalising the concept of groups of Atoms to build arbitrary hierarchies allows users to create AtomGroupGroups, groups of those, and so on. This project could be combined with Project 2.

### Objectives

- Design and implement a class to represent these new groups
- Extend this to the ``chains`` concept and refactor chains to include these
- Generalise existing methods (e.g. center_of_mass) to these new general groups

### Relevant skills

- Python

### Mentors

- @richardjgowers
- @lilyminium
- @fiona-naughton (?)

## Project 4: Cythonise AtomGroup

In pursuit of efficiency and speed, MDAnalysis has been improving its distance calculations with the distopia library. In order to easily interface with MDAnalysis, AtomGroup can be Cythonised such that attributes such as ``.ix`` and ``.positions`` are readily available to the C.

### Objectives

- Implement a Cython version of AtomGroup

### Relevant skills
- Python / Cython

### Mentors
- @richardjgowers
- @hmacdope
- @lilyminium (maybe)

## Project 5: Extend interoperability

MDAnalysis has been pushing towards [interoperability objectives](https://www.mdanalysis.org/2020/08/03/roadmap/). In pursuit of this aim, we have already added converters to the ParmEd and RDKit libraries. We aim to continue this direction by focusing on other relevant packages such as MDTraj, pytraj, OpenBabel, and Psi4.

### Objectives
- Create converter classes to and from MDAnalysis to your chosen package

### Relevant skills
- Python
- Any other language relevant to your chosen package (likely C++)

### Mentors

- @IAlibay
- @lilyminium