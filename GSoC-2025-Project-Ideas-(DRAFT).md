<img src="https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-Vertical.png" title="Google Summer of Code 2023" alt="Google Summer of Code 2023" align="right" width="33%" />

----

**IMPORTANT:** THIS PAGE IS ONLY A DRAFT. Given that there is an application process for organizations — such as MDAnalysis — to participate in the [GSoC](https://summerofcode.withgoogle.com/) program, there is no guarantee that MDAnalysis will be selected by Google as a participating GSoC organization. Once we know more, we will share updates on our [public communication channels](https://www.mdanalysis.org/#participating).

----

Hello, and welcome to MDAnalysis! 

<!-- Please **read [our blog post](https://www.mdanalysis.org/2025/02/28/gsoc2025/)** for important official information. -->

Please see [[our Google Summer of Code wiki page|Google Summer of Code]] for general information, including advice on application writing, and [[our GSoC FAQ|GSoC-FAQ]] for commonly asked questions.

If you just found out about the MDAnalysis Python package from the GSoC website, you can watch the [MDAnalysis 2021 Trailer](https://www.youtube.com/watch?v=uMAfvwFkD3o) [YouTube] to get an overview of the scope of the MDAnalysis package.

### Prerequisites

MDAnalysis is a Python library for the analysis of computer simulations of many-body systems at the molecular scale, spanning use cases from interactions of drugs with proteins to novel materials. For Google Summer of Code, [we are also collaborating](#collaborations) with other organizations and software projects that use MDAnalysis. Our GSoC projects generally require a basic knowledge and hands-on experience in specific areas, so *for our suggested projects, please check carefully the project descriptions to see the associated desirable skills*. Broadly speaking, we found that applicants with experience in molecular dynamics (MD) simulations and the associated analyses -- or equivalent experience in simulations and modeling of molecular systems (physics, biophysics, chemistry, or materials) -- are very successful.

### To Prospective Applicants
If you are interested in taking part, please get in touch on the [GSoC with MDAnalysis Discussion Forum](https://github.com/MDAnalysis/mdanalysis/discussions/categories/gsoc-discussions). Given the GSoC program structure (small, medium, and large projects), letting us know of your intentions to apply and getting acquainted with the project early will be very helpful.

### To Prospective Mentors
MDAnalysis welcomes new mentors; please get in touch on the [developer forum](https://github.com/MDAnalysis/mdanalysis/discussions/categories/development) if you are interested in taking part. We typically expect mentors to be familiar with our development process, as evidenced by contributions to the code base and interactions on the developer forum.

# Overview

See below for a list of projects ideas for [[Google Summer of Code 2025|Google-Summer-Of-Code]].

The currently proposed projects are:

1. Integrating MDAnalysis streaming analysis within WESTPA propagators
2. Dashboard for tracking WESTPA simulation progress
3. Lazy trajectory analysis with Dask and a Lazy Timeseries API
4. Better interfacing of Blender and MDAnalysis
5. HBond interactions from implicit hydrogens
6. Continuous (i.e., non-binary) Interaction Fingerprints (IFPs)
7. Improving ProLIF's 2D interaction visualizations
8. Benchmarking and performance optimization
9. Integrating OpenFolds' per-residue local confidence metric into the topology system

**Or work on your own idea!** Get in contact with us to propose an idea and we will work with you to flesh it out into a full project. Raise an issue in the [Issue Tracker](/MDAnalysis/mdanalysis/issues) or contact us via the [GSoC with MDAnalysis Discussion Forum](https://github.com/MDAnalysis/mdanalysis/discussions/categories/gsoc-discussions).

Look at the [[list of all available mentors for MDAnalysis|Google Summer Of Code#available-mentors]] for potential mentors for your project. Please send all communications to the [discussion forum](https://github.com/MDAnalysis/mdanalysis/discussions/categories/gsoc-discussions) (and don't contact mentors privately). You can certainly ask for the opinion of a specific mentor if you know that their expertise is particularly suitable for your project.

## Collaborations

### WESTPA

[WESTPA](http://westpa.github.io/westpa) (The Weighted Ensemble Simulation Toolkit with Parallelization and Analysis) is a high-performance Python framework for applying the weighted ensemble (WE) path sampling strategy, which enables simulations of processes that are orders of magnitude longer than the simulations themselves. A WE simulation involves an iterative process: many MD simulations are executed in parallel and periodically evaluated to be replicated or terminated based on a set WE resampling criteria. To rigorously apply WE resampling, the MD simulations are analyzed during run time with tools such as MDAnalysis to determine the state of the simulated system.

Read the [WE Overview](https://westpa.github.io/westpa/overview.html); [install the WESTPA package](https://github.com/westpa/westpa/wiki/Installing-WESTPA); and work through tutorials 7.1 and 7.5 of our [tutorials suite](https://github.com/westpa/tutorials) to start learning more about WESTPA.

### Molecular Nodes

Built as an add-on for the popular and industry-leading 3D software [Blender](https://www.blender.org/), [Molecular Nodes](https://bradyajohnston.github.io/MolecularNodes/)(MN) enables import and visualization of complex molecular datasets inside of Blender. Many formats are supported such as static structures, electron density maps, EM (electromagnetic) tomography data and importantly, molecular dynamics simulation trajectories, powered by MDAnalysis. Blender is primarily intended for use via a GUI by artists, but scripting via the python API is also possible, with many potential avenues for automated animation and rendering.

A great overview of the project is the talk given at the [Blender Conference in 2022](https://www.youtube.com/watch?v=adhTmwYwOiA). The [MN documentation](https://bradyajohnston.github.io/MolecularNodes/) includes a lot of information about how to get started, including written and video tutorials, with one [specific to MD trajectory import](https://bradyajohnston.github.io/MolecularNodes/tutorials/03_molecular_dynamics.html). Workshop materials are also publicly available for an online [Introduction to MDAnalysis and Molecular Nodes workshop](https://github.com/MDAnalysis/MDAnalysisWorkshop-Intro0.5Day/tree/feb24-ws) held in February 2024, which includes an interactive tutorial for visualizing imported MDAnalysis data in Molecular Nodes.

It’s important to first familiarize yourself with using Blender and Molecular Nodes via a GUI and some of the quirks that go along with it, before trying to write code for it.

------
# Project summary

The table summarizes the project ideas; long descriptions come after the table (or click on the links under each project name). The difficulty is a somewhat subjective ranking, where *easy* means that we know pretty much what needs to be done, *medium* requires some additional research into best solutions as part of the project, and *hard* is high risk/high reward where we think a solution exists but we will have to work with the student to find it and implement it. The project size is either 90 h (small), 175 h (medium) or 350 h (large) projects.

| project | name                                                                                                                                                      | difficulty | project size | description                                                                                    | skills                      | mentors                                |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|------------------------------------------------------------------------------------------------|-----------------------------|----------------------------------------|
| 1       | [Integrating MDAnalysis streaming analysis within WESTPA propagators](#project-1-integrating-mdanalysis-streaming-analysis-within-westpa-propagators)                                         | medium     | 175 hours   | Integrate MDAnalysis with WESTPA to analyze streamed trajectory data                                                                   | Python (multiprocessing), Networking (TCP/IP), MD Engines                  | @jeremyleung521, @ltchong, @fiona-naughton |
| 2       | [Dashboard for tracking WESTPA simulation progress](#project-2-dashboard-for-tracking-westpa-simulation-progress)                                         | easy     | 90 hours   | Create a graphical user interface to report MD trajectory progress                                                                   | Python (frontend UI, multiprocessing), Networking (TCP/IP)                  | @jeremyleung521, @ltchong, @fiona-naughton, @talagayev |
| 3       | [Lazy trajectory analysis with Dask and a Lazy Timeseries API](#project-3-lazy-trajectory-analysis-with-dask-and-a-lazy-timeseries-api)                                         | medium     | 175 hours   | Build out a lazy reader and timestep interface                                                                   | Dask or lazy computation paradigm, Object-oriented programming, Writing analysis code classes/scripts, Experience with a numpy-like-interface                   | @ljwoods2, @orbeckst, @yuxuanzhuang |
| 4       | [Better interfacing of Blender and MDAnalysis](#project-4-better-interfacing-of-blender-and-mdanalysis)                                         | medium     | 350 hours   | Improve how Blender and Molecular Nodes interface with MDAnalysis to import and animate MD trajectories                                                                   | Python, MDAnalysis, Blender (and programming via its Python API)                  | @yuxuanzhuang, @bradyajohnston |
| 5       | [HBond interactions from implicit hydrogens](#project-5-hbond-interactions-from-implicit-hydrogens)                                         | medium     | 175/350 hours   | Make interaction fingerprints analysis with ProLIF (an MDAKit) more accessible and faster to run                                                                   | Python, RDKit, SMARTS, compchem                  | @cbouy, @talagayev |
| 6       | [Continuous (i.e., non-binary) interaction fingerprints (IFPs)](#project-6-continuous-i-e-non-binary-interaction-fingerprints-ifps)                                         | hard     | 350 hours   | Define thresholds for interactions and implement continuous encoding for interactions                                                                   | Python, RDKit, compchem                  | @cbouy, @talagayev |
| 7       | [Improving ProLIF's 2D interaction visualizations](#project-7-improving-prolif-s-2d-interaction-visualizations)                                         | medium     | 90/175 hours   | Improve ProLIF's "LigNetwork" plot and add 2D visualizations to summarize information in IFPs                                                                   | Python, JavaScript                  | @cbouy, @talagayev |
| 8       | [Benchmarking and performance optimization](#project-8-benchmarking and performance optimization)                                         | easy/medium     | 175/350 hours   | Write benchmarks for automated performance analysis and address performance bottlenecks                                                                   | Python/ASV, Cython                  | @orbeckst, @ljwoods2 |
| 9       | [Integrating OpenFolds' per-residue local confidence metric into the topology system](#project-9-integrating-openfolds-per-residue-local-confidence-metric-into-the-topology-system)                                         | easy/medium     | 90 hours   | Expose the predicted local distance difference test metric (pLDDT) via the MDAnalysis topology system                                                                   | OpenFold or structural prediction tools more generally, Python, Solving parsing problems                  | @ljwoods2 |

## Project 1: Integrating MDAnalysis streaming analysis within WESTPA propagators

### Summary

This project aims to integrate MDAnalysis with [WESTPA](#westpa) to exploit MDAnalysis’s ability to analyze streamed trajectory data generated by WESTPA. This integration will reduce I/O bottlenecks and minimize the runtime needed to analyze a WESTPA simulation before intermittent restarting of the short, completed MD simulations.

### Detailed Description

MDAnalysis is currently an option for extracting and analyzing simulation data for [WESTPA](https://westpa.github.io/westpa/) simulations. This project aims to expand those capabilities by integrating [streaming](https://www.mdanalysis.org/2024/11/03/ASU_streaming_workshop/) directly into WESTPA’s [propagator](https://github.com/westpa/westpa/blob/westpa2/src/westpa/core/propagators/executable.py) [executables](https://github.com/westpa/westpa/wiki/Propagators) and [work managers](https://github.com/westpa/westpa/wiki/Work-Managers-and-Running-with-MPI) for analysis, reducing the need for users to configure the networking. This will include stress testing MDAnalysis’s streaming capabilities, as analysis might involve using networking configurations such as streaming data from many-nodes-to-many-nodes and many-nodes-to-one-nodes.

### Expected Outcomes

1. Stress-testing MDAnalysis streaming
2. Additional propagator executables for integrating MDAnalysis streaming within WESTPA

### Relevant Skills

- Python (multiprocessing)
- Networking (TCP/IP)
- MD Engines

### Related issues/PRs:
- https://github.com/jeremyleung521/westpa/pull/28

### Possible Mentors

- @jeremyleung521
- @ltchong
- @fiona-naughton

### Expected Size of Project

Large (175 hours)

### Difficulty Rating

Medium



