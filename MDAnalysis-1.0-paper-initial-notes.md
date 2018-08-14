We are slowly moving towards MDAnalysis 1.0. This release will freeze the API (until MDAnalysis 2.0) and guarantee backwards compatibility throughout 1.x. We want to write a paper that describes the library and gives the more recent contributors also a chance to get proper academic credit.

This wiki page should act as initial starting point for gathering ideas and hashing out the broad structure. Once we get started in earnest, we will create a separate repository.

## Topics
### Introduction
- domain description
  - challenges and requirements
- history and other similar packages

### Design and Structure of the library
#### Design
Philosophy and what lessons did we learn between initial release and 1.0 and how did they impact the design?
- object oriented
- pythonic
- interactive
- interoperable

#### Organization
Understanding the code base
- core data structures
- library structure
  - core, topology system, "lib"
  - coordinates and topology readers/writers (+ maybe briefly selection writers); note on random access in trajectories
    - trajectory formats, topology formats (table)
    - special topics
      - MemoryReader
      - download from PDB with `fetch_mmtf()`
  - analysis: overview

### Capabilities
This should answer the reader's question "What can MDAnalysis do for me?"

(Ordering of topics? First the "developer" oriented ones on `AtomGroup` etc or rather "user" oriented with analysis first?)

#### Analysis
Ready-made building blocks with a common API
- mention anything already published (ENCORE, water analysis, ...)
- highlights? – add anything here that you'd like to write about

#### Working with MD data: trajectories, topologies, etc
Dealing with MD data in a unified is the core task in MDAnalysis, therefore we support many commonly used formats (and some uncommonly used ones, too):
- topology formats
- trajectory formats
    - special topics
      - MemoryReader
      - ChainReader
      - download from PDB with `fetch_mmtf()`
    - possibly some benchmarks on reading/writing?
- selection writers (brief)
- auxiliaries
- on-the-fly transformations

#### Atom selection and working with AtomGroups

- hierarchy of containers (Atom, AtomGroup, Residue, ResidueGroup, Segment, SegmentGroup) + fragments; indexing, slicing, groupby
- selection language
- set operations with groups
- updating AtomGroup
- highlighting some AtomGroup or Residue methods

### Enabling algorithms
What do we use under the hood?

- distance calculations
  - choose optimal algorithms (eg PR [#2035](https://github.com/MDAnalysis/mdanalysis/pull/2035) and much of @aushsuhane's work — see also his notebooks and gis [GSOC summary](https://gist.github.com/ayushsuhane/fd114cda20e93b0f61a8acb6d25d3276))
- RMSD (just mention QCPROT)
- PBC treatment (hopefully consistent...)
  - user interface
  - algorithms (and perhaps benchmarks to show why we chose what we chose)


### Development process and Community
- development (CI, testing, PR/review/merge)
- broad community (mailing lists, issue tracker), conferences, workshops
- code of conduct

### Example uses
Highlights from the literature 

– something that was accomplished with the help of MDAnalysis, e.g., scientific question answered
- other packages/tools that use MDAnalysis

### Conclusions
summary and future work and plans


## Authorship model
We need to decide on how we want to deal with authorship.
- select few (core developers with recent contributions)
- all core developers, past and present
- anyone who has contributed

@orbeckst feels that authorship should require at a minimum
1. code contributions (commits to develop/master)
2. participation in paper writing

## Journal
The journal prescribes the length of the article. 

Some suggestions
- [PLoS Comp Biol](http://journals.plos.org/ploscompbiol/) ([software paper](http://journals.plos.org/ploscompbiol/s/journal-information#loc-contents), requires presubmission inquiry; no length limitations; [authorship policy](http://journals.plos.org/ploscompbiol/s/authorship) requires "Substantial contributions to conception and design, acquisition of data, or analysis and interpretation of data" + more), *Open Access*
- [J Comp Theory Comp](https://pubs.acs.org/journal/jctcce) (no length limitations as far as I can see) immediate *Gold Open Access* available ($4,000)
- [J Comp Chem](https://onlinelibrary.wiley.com/journal/1096987x) ([Software News and Updates](https://onlinelibrary.wiley.com/page/journal/1096987x/homepage/forauthors.html), no length limitations(?)) *Gold Open Access* available
- [Biophys J](https://www.cell.com/biophysj/home) ([Computational Tools](https://www.cell.com/biophysj/article-types), max 5 pages (see [author guidelines (PDF)](https://www.cell.com/pb-assets/journals/society/biophysj/PDFs/author-guidelines.pdf)), *Open access* available
- [Software X](https://www.journals.elsevier.com/softwarex/) (max 6 pages) [Open Access](https://www.elsevier.com/about/policies/open-access-licenses)




