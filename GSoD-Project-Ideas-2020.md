<img src="https://developers.google.com/season-of-docs/images/SeasonofDocs_Icon_Grey_300ppi_trimmed.png" width="33%" title="Google Season of Docs 2020" alt="Google Season of Docs 2020" align="right"/>

MDAnalysis is applying for [Google Season of Docs](https://developers.google.com/season-of-docs/) 2020. We would love to work with a technical writer to improve and extend our documentation. 


## Projects (GSoD 2020)

| Project | Name                                           | Description                                                                                                           | Mentors |
|---------|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|---------|
| 1       | [Background and algorithms](#under-the-hood-the-algorithms-of-analysis)                     | Introduce and explain the algorithms behind MDAnalysis (starting from   existing docs)                                | ??      |
| 2       | [Migration guide and cheat sheet](#migration-guide-and-cheat-sheet)                | Concisely summarise how to do common tasks in MDAnalysis, and create a   guide for users from other analysis packages | ??      |
| 3       | [Best practices for coding with MDAnalysis](#best-practices-for-coding-with-mdanalysis)      | Create a guide for new developers explaining best practices for writing   analysis                                    | ??      |
| 4       | [Handling data from specific MD engines/formats](#handling-data-from-specific-md-engines) | In-depth guide to working with specific formats                                                                       | ??      |

### Under the hood: the algorithms of analysis

MDAnalysis is frequently used for data analysis that is published in scientific literature. In turn, most of its analysis methods implement published algorithms. Users should be able to understand how the analysis is performed, without needing to look at the code or potentially closed-access publications. We envision a resource similar to scikit-learn's user guide: an in-depth document that explains how each algorithm works, which questions it can answer, what kind of data is best suited for it, and tips and potential pitfalls. This would require diagrams, graphs, and an emphasis on citations.

Most tutorials in the user guide already summarise the analysis scheme in question and link to further resources; this can be a starting point for the technical writer. However, the tutorials are necessarily streamlined to introduce the code to an audience already familiar with simulation concepts. A guide to the algorithms should focus on introducing and explaining the point of the analysis rather than how to do it.

Topics to be included:

* algorithms for distance calculations, including treatment of periodic boundaries
* treatment of periodic boundaries in different contexts; un/wrapping of molecules
* algorithms for commonly performed analysis

### Migration guide and cheat sheet

Many users of MDAnalysis come with previous experience with other analysis packages; they are already familiar with the standard analysis algorithms, so they are reading the documentation to understand the interface and syntax. We are looking for a 1-2 page "cheat sheet" of common tasks as a first resource; this can be followed by a longer migration guide that explains how to perform analysis in other analysis packages, in MDAnalysis.

A technical writer for this project would need to survey users on what the most common tasks are, and what would be useful on the cheat sheet. Developers can also help in identifying FAQs. The writer can adapt existing tutorials in the User Guide for the examples. The developers will work with them to identify popular analysis tasks from other packages, and how to perform the same in MDAnalysis.

Common tasks to be included:

* labelling structures with B-factors and writing it out to PDB for visualisation
* trajectory conversion
* RMSD/F analysis

### Best practices for coding with MDAnalysis

MDAnalysis provides a modular toolkit for easily implementing custom analysis methods. To do so, it relies on metaprogramming and data structures that are unintuitive for the average Python user. We would like to extend the existing developer guide by adding a best practices guide for writing performant analysis. This would include a list of antipatterns to avoid. It could also include other commonly overlooked considerations, such as when and how we "guess" information from data.

### Handling data from specific MD engines

MDAnalysis supports reading data from a wide variety of formats, each with their own idiosyncrasies. User expectations often do not align with MDAnalysis actually handles data from a particular format. In-depth documentation on how to deal with data from specific engines both clarifies what MDAnalysis is doing under the hood, and empowers users to write their own input parser if they need to.

The user guide can serve as a starting point. It has a page on each file format, along with notes on particular implementation quirks. 

## Current documentation

At the moment, the primary sources of information for users are:
- the [user guide](https://www.mdanalysis.org/UserGuide), which contains [example jupyter notebooks](https://github.com/MDAnalysis/UserGuide/tree/master/doc/source/examples)
- the [package documentation](https://www.mdanalysis.org/docs)
- the most recent scientific article on MDAnalysis: R. J. Gowers et al. _MDAnalysis: A Python package for the rapid analysis of molecular dynamics simulations._ _In_ S. Benthall and S. Rostrup, editors, _Proceedings of the 15th Python in Science Conference_, pages 98-105, Austin, TX, 2016. SciPy, doi:[10.25080/majora-629e541a-00e](https://doi.org/10.25080/majora-629e541a-00e).
- [Workshop materials](https://www.mdanalysis.org/WorkshopHackathon2018/)

Additional resources include:
- [other Jupyter notebooks](http://nbviewer.jupyter.org/github/MDAnalysis/binder-notebook/tree/master/notebooks/) (also available as [live binder notebooks](https://mybinder.org/v2/gh/MDAnalysis/binder-notebook/master?filepath=notebooks); possibly outdated)
- two [videos](https://www.mdanalysis.org/pages/learning_MDAnalysis/#videos) from conference presentations
