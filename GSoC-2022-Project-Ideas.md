<img src="https://camo.githubusercontent.com/05e55fdeb322d38c83951fea6dc67b4f8af847b57856f3e99e20e167470216f4/68747470733a2f2f626c6f676765722e676f6f676c6575736572636f6e74656e742e636f6d2f696d672f612f415676587345683952506d4863326b646b6178566a4e3878716b612d4253366432766f4f684b7a78364c3477614a784e586d775f61436271627935467551695f6b59506258587a415230445075687961786f686c7532517768684a712d797a354168526e6c494a657178367a586b7772457a694f5a71435f496762765039325a666768676770633079746438772d646130362d44436553594d65386168314a715239744547666863665a734266456458526e4853646258486b7468304a4f32763d73343030" title="Google Summer of Code 2022" alt="Google Summer of Code 2022" align="right"/>


The MDAnalysis organisation has NOT YET been accepted for GSoC 2022. 
<!-- Please **read [our blog post](https://www.mdanalysis.org/2021/03/09/gsoc2021/)**.
-->

<i>To prospective applicants:</i> if you are interested in taking part, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel). Given this year's changes to the GSOC program structure (medium and long projects), letting us know of your intentions to apply and getting acquainted with the project early will be very helpful.

<i>To prospective mentors:</i> MDAnalysis welcomes new mentors, please do get in touch on the [developer list](https://groups.google.com/forum/#!forum/mdnalysis-devel) if you are interested in taking part. We typically expect mentors to be familiar with our development process as evidenced by contributions to the code base and interactions on the developer mailing list.

# Overview

A list of projects ideas for [[Google Summer of Code 2022|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Molecular volume and surface analysis
2. Generalisation of groups
3. Cythonisation of AtomGroup
4. Extend MDAnalysis interoperability
5. General unit cell representation


**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [developer Google group](https://groups.google.com/forum/#!forum/mdnalysis-devel).

You can find the list of all available mentors for MDAnalysis [here](https://github.com/MDAnalysis/mdanalysis/wiki/Google-Summer-Of-Code#available-mentors).

------
# Project summary

See below for long descriptions. The difficulty is a somewhat subjective ranking, where "easy" means that we know pretty much what needs to be done, "medium" requires some additional research into best solutions as part of the project, and "challenging" is high risk/high reward where we think a solution exists but we will have to work with the student to find it and implement it.

| project | name                                                                                                                                                      | difficulty | description                                                                                    | skills                      | mentors                                |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------------------------------------------------------------------------------------------|-----------------------------|----------------------------------------|
| 1       | [Molecular volume and surface analysis](#project-1-molecular-volume-and-surface-analysis) | easy       | use an existing package for molecular surface area calculations to build a new analysis module | Python, MDAnalysis.analysis | @orbeckst, @IAlibay, @hmacdope  |
| 2       | [Generalise Groups](#project-2-generalise-groups)                                         | medium     | Generalise concept of groups                                                                   | Python                      | @lilyminium, @fiona-naughton, @richardjgowers, @IAlibay |
| 3       | [Cythonisation of AtomGroup](#project-3-cythonise-atomgroup)                              | hard      | Cythonise AtomGroup for use with C/++                                                          | Python, Cython, C/++        | @richardjgowers, @hmacdope|
| 4       | [Extend MDAnalysis Interoperability](#project-4-extend-interoperability)                  | medium     | Extend converters module to other relevant packages                                            | Python                      | @lilyminium, @IAlibay, @fiona-naughton, @hmacdope  |
| 5       | [General unit cell representation](#project-5-general-unit-cell-representation)                  | easy     |  change unit cell representation to keep track of box rotations and so improve analysis of simulations under periodic boundary conditions | Python                      | @orbeckst, @fiona-naughton  |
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
It then follows that it is useful to consider many such groupings as an array of quasi-particles, leading to something like an AtomGroup-Group or BeadGroup.

The goal of this project is to generalise the concept of groups of Atoms to build arbitrary hierarchies allows users to create AtomGroupGroups, groups of those, and so on. 


For systems with aromatic rings (eg benzene like structures), these rings can be defined as a position (ie the center of the ring) but also a vector representing the direction they are facing.
This could be implemented as a special case of `AtomGroupGroup` which also defines a directionality.

### Objectives

- Design and implement a class to represent these new groups
- Extend this to the ``chains`` concept and refactor chains to include these
- Generalise existing methods (e.g. center_of_mass) to these new general groups

Possibly:

- Implementing a RingClass, which is the special case of the array of grouped atoms
- Implementing ring finding functions to quickly define these groups
- Basic RingGroup based analysis, eg angle between rings, pi-stacking identification.

### Relevant skills

- Python
- Graph theory (eg the networkx package)

### Related issues:
- https://github.com/MDAnalysis/mdanalysis/issues/1861
- https://github.com/MDAnalysis/mdanalysis/issues/2188

### Mentors

- @richardjgowers
- @lilyminium
- @fiona-naughton
- @IAlibay

## Project 3: Cythonise AtomGroup

In pursuit of efficiency and speed, MDAnalysis has been improving its distance calculations with the distopia library. In order to easily interface with MDAnalysis, AtomGroup can be Cythonised such that attributes such as ``.ix`` and ``.positions`` are readily available to the C.

### Objectives

- Implement a Cython version of AtomGroup

### Relevant skills
- Python / Cython

### Mentors
- @richardjgowers
- @hmacdope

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

## Project 5: General unit cell representation

Most MD simulations are performed under [periodic boundary conditions](https://en.wikipedia.org/wiki/Periodic_boundary_conditions) (PBC). This means that the simulated system is effectively infinite in extent but repeats itself in each dimension. Most simulation codes (and MDAnalysis) describe the simulation box (or cell) as a triclinic unit cell, with cube, orthorhombic (brick), rhombic dodecahderal, truncated octahedron, hexagonal prism as special cases. The current standard representation in MDAnalysis (in the [Timestep.dimensions](https://docs.mdanalysis.org/stable/documentation_pages/coordinates/base.html#MDAnalysis.coordinates.base.Timestep.dimensions) attribute) uses the length of the three triclinic basis vectors A, B, C and their angles with each other alpha, beta, gamma (see [wikipedia: Triclinic crystal system](https://en.wikipedia.org/wiki/Triclinic_crystal_system):
![wikipedia: triclinic crystal](https://en.wikipedia.org/wiki/Triclinic_crystal_system#/media/File:Triclinic.svg)
Alternatively, we represent the box by the three box vectors `e1`, `e2`, `e3` in the [Timestep.triclinic_dimensions](https://docs.mdanalysis.org/stable/documentation_pages/coordinates/base.html#MDAnalysis.coordinates.base.Timestep.triclinic_dimensions). Both representations *assume that the box is always oriented such that the A (or `e1`) basis vector is along [1, 0, 0] (x-axis) and that A and B (`e1` and `e2`) are in the X-Y plane.** 

During analysis, MD trajectories are often structurally superimposed on a central solute such as a protein or part of a protein (see [Coordinate Fitting and Alignment](https://docs.mdanalysis.org/stable/documentation_pages/analysis/align.html). This procedure **rotates** (and translates) the unitcell but the current unitcell representation **is not able to track these rotations**. This becomes a problem when one wants to **reconstruct a complete infinite system of the fitted trajectory** (for instance, for [calculating densities](https://docs.mdanalysis.org/stable/documentation_pages/analysis/density.html)).

### Objectives
1. Implement a general unitcell description in MDAnalysis that can keep track of rotations.
2. Test it with typical analysis tasks for fitted trajectories (density, radial distribution function).

### Relevant skills
- Python
- geometry of rotations and translations (linear algebra)

### Mentors
- @orbeckst
- @fiona-naughton