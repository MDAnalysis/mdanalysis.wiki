<img src="https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-Vertical.png" title="Google Summer of Code 2022" alt="Google Summer of Code 2022" align="right" width="33%" />


The MDAnalysis organisation has NOT YET been accepted for GSoC 2022. 
<!-- Please **read [our blog post](https://www.mdanalysis.org/2021/03/09/gsoc2021/)**.
-->
Please see our [[Google Summer of Code]] wiki page for some general information.

<i>To prospective applicants:</i> if you are interested in taking part, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel). Given this year's changes to the GSOC program structure (medium and long projects), letting us know of your intentions to apply and getting acquainted with the project early will be very helpful.

<i>To prospective mentors:</i> MDAnalysis welcomes new mentors, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel) if you are interested in taking part. We typically expect mentors to be familiar with our development process as evidenced by contributions to the code base and interactions on the developer mailing list.

# Overview

A list of projects ideas for [[Google Summer of Code 2022|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Molecular volume and surface analysis
2. Generalise groups
3. Adding type hint support to the MDAnalysis library
4. Extend MDAnalysis interoperability
5. Benchmarking and performance optimization
6. Context-aware guessers

**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [developer Google group](https://groups.google.com/forum/#!forum/mdnalysis-devel).

You can find the list of all available mentors for MDAnalysis [here](https://github.com/MDAnalysis/mdanalysis/wiki/Google-Summer-Of-Code#available-mentors).

------
# Project summary

See below for long descriptions. The difficulty is a somewhat subjective ranking, where "easy" means that we know pretty much what needs to be done, "medium" requires some additional research into best solutions as part of the project, and "challenging" is high risk/high reward where we think a solution exists but we will have to work with the student to find it and implement it.

| project | name                                                                                                                                                      | difficulty | description                                                                                    | skills                      | mentors                                |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------------------------------------------------------------------------------------------|-----------------------------|----------------------------------------|
| 1       | [Molecular volume and surface analysis](#project-1-molecular-volume-and-surface-analysis) | easy       | use an existing package for molecular surface area calculations to build a new analysis module | Python, MDAnalysis.analysis | @orbeckst, @IAlibay, @hmacdope  |
| 2       | [Generalise Groups](#project-2-generalise-groups)                                         | medium     | Generalise concept of groups                                                                   | Python, NetworkX, Molecular modelling                  | @lilyminium, @fiona-naughton, @richardjgowers, @IAlibay, @micaela-matta |
| 3       | [Type hinting](#project-3-type-hinting)                              | medium      | Add type hints to the MDAnalysis library                                                          | Python        | @IAlibay, @jbarnoud |
| 4       | [Extend MDAnalysis Interoperability](#project-4-extend-interoperability)                  | medium     | Extend converters module to other relevant packages                                            | Python                      | @lilyminium, @IAlibay, @fiona-naughton, @hmacdope  |
| 5       | [Benchmarking and performance optimization](#project-5-benchmarking-and-performance-optimization)                  | medium     |  write benchmarks for automated performance analysis and address performance bottlenecks | Python                      | @hmacdope, @orbeckst, @jbarnoud  |
| 6       | [Context-aware guessers](#project-6-context-aware-guessers) | medium | Extend how the library guesses properties such as bonds, masses or atom symbols; and write guessers that know about the context of the system (database of origin, force field...) | Python, Molecular modelling | @jbarnoud |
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

Stretch goals
1. benchmark performance 
2. depending on the performance we might also want to implement a parallel version of the analysis class in [PMDA](https://www.mdanalysis.org/pmda/), which is easy once we have a standard MDAnalysis analysis class.

### Mentors
- @richardjgowers
- @IAlibay
- @orbeckst
- @hmacdope

## Project 2: Generalise Groups
It is common to want to consider a group of atoms as a single site/particle, for example defining the position of a water molecule (or a larger solvent) as its center of mass. 
It then follows that it is useful to consider many such groupings as an array of quasi-particles, leading to something like an AtomGroup-Group. 

The goal of this project is to generalise the concept of groups of Atoms to define `AtomGroupGroups`, specifically implementing 2 new classes:  RingGroup and BeadGroup.  

- BeadGroup: groups of atoms that can be represented as a single site/particle. This could be used for analysis purposes, as well as to define coarse-grained beads.

- RingGroup: aromatic rings (eg benzene, nucleobases etc.) can be defined by their position (the geometric center of the ring) and their normal vector (the direction they are facing). This class could be implemented as a special case of `AtomGroupGroup` which also defines a directionality.

### Objectives

- Design and implement an `AtomGroupGroups` class to represent these new groups
- Generalise existing methods (e.g. center_of_mass) to `AtomGroupGroups`
- Implement BeadGroup as an `AtomGroupGroup`
- Implement RingGroup, as a special case of `AtomGroupGroups`
- Implement ring finding functions to quickly define these groups
- Basic RingGroup based analysis, eg angle between rings, pi-stacking identification.

### Relevant skills

- Python
- Graph theory (eg the [NetworkX](https://networkx.org) package)
- Chemistry 

### Related issues:
- https://github.com/MDAnalysis/mdanalysis/issues/1861
- https://github.com/MDAnalysis/mdanalysis/issues/2188

### Mentors

- @richardjgowers
- @lilyminium
- @fiona-naughton
- @IAlibay
- @micaela-matta

## Project 3: Type hinting

While python is a dynamically typed language, it allows annotating the type of variables and function signatures. Such annotations can be helpful documentation, they can also help developers using IDEs by allowing better completion and error detection. Most importantly, it allows static code analysis to detect possible errors before runtime.

With this project, we aim to annotate as much of the library as possible. This will let MDAnalysis benefit from these annotations, but also let downstream projects use annotations when using MDAnalysis.

### Objectives

- Set up type analysis in the continuous integration pipeline
- Design a best-in-class annotation scheme that is informative, easy to use, and catch the most errors
- Annotate as much of the code as possible
- Document the type system for MDAnalysis contributors and for downstream users

### Relevant skills
- Python

### Mentors
- @IAlibay
- @jbarnoud

## Project 4: Extend interoperability

MDAnalysis has been pushing towards [interoperability objectives](https://www.mdanalysis.org/2020/08/03/roadmap/). In pursuit of this aim, we have already added converters to the ParmEd and RDKit libraries. We aim to continue this direction by focusing on other relevant packages such as MDTraj, pytraj, OpenBabel, and Psi4.

### Objectives
- Create converter classes to and from MDAnalysis to your chosen package

### Relevant skills
- Python
- Any other language relevant to your chosen package (likely C++)

### Mentors

- @IAlibay
- @lilyminium
- @fiona-naughton

## Project 5: Benchmarking and performance optimization

The performance of the MDAnalysis library is assessed by automated benchmarks with [ASV](https://github.com/airspeed-velocity/asv/). The [benchmarks](https://www.mdanalysis.org/benchmarks/) are publicly available and are updated every night.

The goal of this project is to increase the performance assessment coverage and identify code that should be improved.

### Objectives
1. Write benchmark cases.
2. Analyze the performance history to identify code that needs to be improved.

### Relevant skills
- Python

### Mentors
- @orbeckst
- @hmacdope
- @jbarnoud

## Project 6: Context-aware guessers

Most topology file formats do not contain every information known about the system. This is because some of this information is implicit. However, the assumptions made by the file are only valid in a given context. Traditionally, MDAnalysis guesses atomic bonding, atom elements, and masses. Such guesses assume the system contains atoms simulated with their natural mass and named according to some conventions. This breaks for coarse-grained systems but also with some atomistic models.

This project aims at writing guessers that are aware of the context of the system. This will require adapting the universe creation so a user can provide a context and write a series of guesses for various contexts such as the PDB or the Martini force-field.

### Objectives

1. Design a way to provide a guessing context
2. Adapt the Universe creation to account for user-provided context
3. Write, test, and document a strict PDB guesser
4. Write, test, and document a Martini guesser

### Relevant skills

- Python
- Molecular modelling to understand the properties being guessed

### Mentors

- @jbarnoud