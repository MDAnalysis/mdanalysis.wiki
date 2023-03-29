<img src="https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-Vertical.png" title="Google Summer of Code 2023" alt="Google Summer of Code 2023" align="right" width="33%" />

Hello, and welcome to MDAnalysis! 

Please **read [our blog post](https://www.mdanalysis.org/2023/02/22/gsoc2023/)** for important official information.

Please see [[our Google Summer of Code wiki page|Google Summer of Code]] for some general information, including advice on application writing and also see [[our GSoC FAQ|GSoC-FAQ]] for commonly asked questions.

If you just found out about the MDAnalysis Python package from the GSoC website, you can have a look at the [MDAnalysis 2021 Trailer](https://www.youtube.com/watch?v=uMAfvwFkD3o) [YouTube] to get an overview of the scope of the MDAnalysis package.

### Prerequisites

MDAnalysis is a Python library for the analysis of computer simulations of many-body systems at the molecular scale, spanning use cases from interactions of drugs with proteins to novel materials. Therefore, our GSoC projects usually require a basic knowledge and hands-on experience of molecular dynamics simulations and the associated analyses, or equivalent experience in simulations and modelling of molecular systems (physics, biophysics, chemistry, or materials). *For our suggested projects, please check carefully the project descriptions to see the associated desirable skills.*

### To Prospective Applicants
If you are interested in taking part, please do get in touch on the [GSoC with MDAnalysis list](https://groups.google.com/a/mdanalysis.org/g/gsoc). Given the GSoC program structure (medium and long projects), letting us know of your intentions to apply and getting acquainted with the project early will be very helpful.

### To Prospective Mentors
MDAnalysis welcomes new mentors, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel) if you are interested in taking part. We typically expect mentors to be familiar with our development process as evidenced by contributions to the code base and interactions on the developer mailing list.

# Overview

A list of projects ideas for [[Google Summer of Code 2023|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Generalise groups
2. Extend MDAnalysis interoperability
4. Benchmarking and performance optimization
5. Transport property calculations
6. Implementation of parallel analysis framework

**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [GSoC with MDAnalysis Google group](https://groups.google.com/a/mdanalysis.org/g/gsoc).

Look at the [[list of all available mentors for MDAnalysis|Google Summer Of Code#available-mentors]] for potential mentors for your project. Please send all communications to the mailing list (and don't contact mentors privately). You can certainly ask for the opinion of a specific mentor if you know that their expertise is particularly suitable for your project.

------
# Project summary

The table summarizes the project ideas; long descriptions come after the table (or click on the links under each project name). The difficulty is a somewhat subjective ranking, where *easy* means that we know pretty much what needs to be done, *medium* requires some additional research into best solutions as part of the project, and *hard* is high risk/high reward where we think a solution exists but we will have to work with the student to find it and implement it. The project size is either 175 h (medium) or 350 h (long) projects.

| project | name                                                                                                                                                      | difficulty | project size | description                                                                                    | skills                      | mentors                                |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|-----------------------------|----------------------------------------|
| 1       | [Generalise Groups](#project-1-bead-and-ring-groups)                                         | hard     | 350 hours   | Generalise concept of groups                                                                   | Python, NetworkX, Molecular modelling                  | @fiona-naughton, @richardjgowers, @yuxuanzhuang, @RMeli |
| 2       | [Extend MDAnalysis Interoperability](#project-2-extend-interoperability)                  | medium     | 350 hours   | Extend converters module to other relevant packages                                            | Python, Molecular Modelling                      | @fiona-naughton, @hmacdope, @yuxuanzhuang, @RMeli|
| 3       | [Benchmarking and performance optimization](#project-3-benchmarking-and-performance-optimization)                  | medium/hard     | 175 hours   |  write benchmarks for automated performance analysis and address performance bottlenecks | Python, Molecular Modelling                      | @hmacdope, @orbeckst, @RMeli, @ianmkenney |
| 4       | [Transport property calculations](#project-4-transport-property-calculations) | medium     | 350 hours   |  write analysis code to calculate physical transport properties | Python, Physics/Mathematics      | @orionarcher, @hmacdope |
| 5       | [Implementation of parallel analysis framework](#project-5-implementation-of-parallel-analysis-in-mdanalysis) | hard     | 350 hours   |  implement parallel framework in MDAnalysis| Python, Parallel Programming, Molecular Modelling      | @yuxuanzhuang, @orbeckst, @RMeli, @ianmkenney |

<!--
| 3       | [Molecular volume and surface analysis](#project-3-molecular-volume-and-surface-analysis) | medium       | 175 hours | use an existing package for molecular surface area calculations to build a new analysis module | Python, MDAnalysis.analysis, Molecular Modelling | @orbeckst, @IAlibay, @hmacdope, @yuxuanzhuang, @RMeli |
-->

## Project 1: Bead and Ring Groups
It is common to want to consider a group of atoms as a single site/particle, for example defining the position of a water molecule (or a larger solvent) as its center of mass. 
It then follows that it is useful to consider many such groupings as an array of quasi-particles, leading to something like an `AtomGroup`-Group, e.g. a Group representing a solvent where each item in the Group is a single molecule.
The goal of this project is to make two such groupings, `BeadGroup` and `RingGroup`:

- `BeadGroup`: groups of atoms that can be represented as a single site/particle. This could be used for analysis purposes, as well as to define coarse-grained beads.
- `RingGroup`: aromatic rings (eg benzene, nucleobases etc.) can be defined by their position (the geometric center of the ring) and their normal vector (the direction they are facing). This class would be implemented as a special case of `BeadGroup` which also defines a directionality.

### Objectives

1. Design and implement a `BeadGroup` class to represent a container of many groupings of atoms
2. Generalise existing methods (e.g. center_of_mass) to `BeadGroup`
3. Implement `RingGroup`, as a special case of `BeadGroup`
4. Implement ring finding functions to quickly define these groups
5. Implement basic `RingGroup` analysis functions, eg angle between rings, π-stacking identification.

### Relevant skills

- Python
- Graph theory (eg the [NetworkX](https://networkx.org) package)
- Molecular modelling
- Chemistry 

### Related issues:
- https://github.com/MDAnalysis/mdanalysis/issues/1861
- https://github.com/MDAnalysis/mdanalysis/issues/2188

### Mentors

- @richardjgowers
- @fiona-naughton
- @RMeli
- @yuxuanzhang


## Project 2: Extend interoperability

MDAnalysis has been pushing towards [interoperability objectives](https://www.mdanalysis.org/2020/08/03/roadmap/). In pursuit of this aim, we have already added converters to the ParmEd and RDKit libraries. We aim to continue this direction by focusing on other relevant packages such as MDTraj, pytraj, OpenBabel, and Psi4.

### Objectives
- Create converter classes to and from MDAnalysis to your chosen package(s)

### Relevant skills
- Python
- Any other language relevant to your chosen package (likely C++)
- Basic knowledge of the chosen package(s)
- Molecular Dynamics/Cheminformatics/Quantum Chemistry (depending on the chosen package)

### Mentors

- @fiona-naughton
- @hmacdope
- @RMeli
- @yuxuanzhuang

<!--
## Project 3: Molecular volume and surface analysis

It is often necessary to measure volume and surface area of a biomolecule or parts of it over a MD trajectory. MDAnalysis is currently lacking this important functionality. In this project you will implement an analysis class that calculates the molecular volume and area for an atomgroup as a function of time. See issue [#2439](https://github.com/MDAnalysis/mdanalysis/issues/2439).

The [FreeSASA](http://freesasa.github.io/) library appears to be a suitable tool to integrate into MDAnalysis. It comes under MIT license and has a C core and python bindings:
* C-library: https://github.com/mittinatten/freesasa
* Python bindings: https://github.com/freesasa/freesasa-python

> By default Lee & Richards' algorithm is used, but Shrake & Rupley's is also available.

Simon Mitternacht (2016) FreeSASA: An open source C library for solvent accessible surface area calculation. F1000Research 5:189 (doi: [10.12688/f1000research.7931.1](https://doi.org/10.12688/f1000research.7931.1))

### Objectives

For this project you would:

1. figure out if [freesasa](https://github.com/mittinatten/freesasa) and  [freesasa-python](https://github.com/freesasa/freesasa-python) can be installed as pip and conda package; if necessary create the conda packages (on conda-forge)
2. create test cases (use existing files in MDA and run external implementation for reference)
3. create a analysis module `MDAnalysis.analysis.sasa` using the [MDAnalysis.analysis.base.AnalysisBase](https://www.mdanalysis.org/docs/documentation_pages/analysis/base.html) framework.

Stretch goals:

1. benchmark performance 
2. depending on the performance we might also want to implement a parallel version of the analysis class in [PMDA](https://www.mdanalysis.org/pmda/), which is easy once we have a standard MDAnalysis analysis class.

### Relevant skills

- Python
- Basic knowledge of C/C++
- Molecular modelling
- Chemistry/Physics

### Mentors
- @richardjgowers
- @orbeckst
- @hmacdope
- @RMeli

-->

## Project 3: Benchmarking and performance optimization

The performance of the MDAnalysis library is assessed by automated benchmarks with [ASV](https://github.com/airspeed-velocity/asv/). The [benchmarks](https://www.mdanalysis.org/benchmarks/) are publicly available and are updated every night.

The goal of this project is to increase the performance assessment coverage and identify code that should be improved.

### Objectives
1. Write benchmark cases.
2. Analyze the performance history to identify code that needs to be improved.
3. Optimize the code for at least one of the discovered performance bottlenecks.

### Relevant skills
- Python

### Mentors
- @orbeckst
- @hmacdope
- @RMeli
- @ianmkenney

## Project 4: Transport property calculations

Diffusivity and conductivity are key properties of many molecular systems. MDAnalysis currently lacks a way to easily calculate these properties.

### Objectives
1. Implement self-diffusivity coefficient calculations
2. Implement conductivity calculations with Nernst-Einstein and Green-Kubo methods

### Relevant skills

- Python
- Mathematics/Physics

### Mentors

- @orionarcher
- @hmacdope

## Project 5: Implementation of parallel analysis in MDAnalysis
Accelerating the speed of trajectory analysis is crucial with the increasing accessibility of exascale computational resources. MDAnalysis has, since v2.0, implemented serialization protocol for almost all the fundamental components. However, we still lack a basic framework to implement a seamless way to convert current analysis methods into parallel-ready.

### Objectives
- Refactor existing methods from `pmda` into AnalysisBase
- Design code structure to accommodate different parallel engine backends e.g. dask, joblib, mpi?
- Guess function to get the optimal number of blocks/cores

### Relevant skills
- Python
- Parallel Programming
- Chemistry/Molecular Dynamics, Molecular modelling

### Mentors
- @yuxuanzhuang
- @orbeckst
- @RMeli
- @ianmkenney