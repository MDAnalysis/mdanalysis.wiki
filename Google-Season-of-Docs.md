NumFocus will apply as an umbrella org for Google Season of Docs. MDAnalysis is interested in the program. As part of the NumFocus application we need to contribute the following (by April 14).

# Deadlines
* NumFocus: April 14
* https://developers.google.com/season-of-docs/docs/timeline

## MDAnalysis contribs to NumFOCUS proposal

1. List previous experience with technical writers or documentation: If you or any of your mentors have worked with technical writers before, or have developed documentation, please mention this. Describe the documentation that you produced and the ways in which you worked with the technical writer. For example, describe any review processes that you used, or how the technical writer's skills were useful to your project. Explain how this previous experience may help you to work with a technical writer in Season of Docs.
   - We have not had any technical writers work on the MDAnalysis docs.

2. Summarize your project's approach to documentation work: How does new documentation get written? How does existing documentation get reviewed and/or updated? How are documentation tasks shared among contributors? Is there anyone in the project in charge of documentation?
   - Developers write Python doc strings (API docs) and sometimes module-level overview and example docs. 
   - During code review on a pull request, docs are also reviewed. 
   - Docs are updated when code is updated or in response to user comments. Missing or outdated docs are logged on the [issue tracker](https://github.com/MDAnalysis/mdanalysis/issues) and tagged with the [Component-Docs](https://github.com/MDAnalysis/mdanalysis/issues?q=is%3Aopen+is%3Aissue+label%3AComponent-Docs) label.
   - API docs are reasonably complete because developers have to write them for all public-facing code according to our [documentation guidelines](https://github.com/MDAnalysis/mdanalysis/wiki/WritingDocumentation#guidelines). PRs are not merged without docs. 
   - Documentation writers should follow the [Writing Documentation](https://github.com/MDAnalysis/mdanalysis/wiki/WritingDocumentation) style guide and rules.
   - Core developers share the responsibility for the documentation.

3. Let us know whether you have participated in GSoC before. If yes, describe your achievements in that program and explain how this experience may influence the way you work in Season of Docs.

   - MDAnalysis has continually participated in GSoC since 2016 (first under the PSF and then under the NumFOCUS umbrella). We mentored 5 students so far who all successfully completed the program and all contributed useful features to the project (2018 (2 students, see [Release 0.19.x](https://www.mdanalysis.org/2018/12/01/release-0.19.x/), 2017 (1 student, see [Release 0.17.0](https://www.mdanalysis.org/2018/01/30/release-0.17.0/), 2016 (2 students, see [release 0.16.0](https://www.mdanalysis.org/2017/04/10/release-0.16.0/))). 
   - Our mentors have experience in introducing students to the code base and know how to explain the scientific motivation for the project to students who are not involved in molecular simulations. The latter is important for GSoD because a technical writer needs to understand what motivates our users and what they are looking for. We will teach the writer how to use MDAnalysis (with the help of our [basic tutorial](https://www.mdanalysis.org/MDAnalysisTutorial/), our [Workshop materials](https://www.mdanalysis.org/WorkshopHackathon2018/) and [example Jupyter notebooks](http://nbviewer.jupyter.org/github/MDAnalysis/binder-notebook/tree/master/notebooks/) (also available as [live binder notebooks](https://mybinder.org/v2/gh/MDAnalysis/binder-notebook/master?filepath=notebooks)) so that she or he is in a better position to evaluate existing examples and collaborate with the developers to develop better examples. We know how important it is to maintain ongoing communication and will be responsive via issue tracker/email/zoom teleconference.
   - We know that new developers need to have some guidelines on what the rules are that everyone else follows. We have been creating [developer documentation](https://github.com/MDAnalysis/mdanalysis/wiki/Guide-for-Developers) on the [wiki](https://github.com/MDAnalysis/mdanalysis/wiki), including the [Code Style Guide](https://github.com/MDAnalysis/mdanalysis/wiki/Style-Guide) and [Documentation Guidelines](https://github.com/MDAnalysis/mdanalysis/wiki/WritingDocumentation), which also describe how to build and preview the documentation.

## Project ideas
Please fill out your ideas list describing in some detail the project(s) that you envision a technical writer could work on during the program:
Similar to GSoC, the quality of the ideas list will matter most in terms of whether we are accepted. We recommend you focus on one or two ideas and give detailed information on them. 
Empty .md docs have been created already; find your project's here: https://github.com/numfocus/gsod/tree/master/2019 
Remember: most likely, the writer you get will initially not be familiar with your project. You will need to teach them the basics to use it and start the documentation work. Keep this in mind when composing your ideas list.
Google provides examples of ideas in the instructions: https://developers.google.com/season-of-docs/docs/project-ideas

The list of ideas for GSoD is maintained at https://github.com/numfocus/gsod/blob/master/2019/MDAnalysis_ideas_list.md (perform a PR). 

----

Feedback from our users indicates that they like to use MDAnalysis but wished that the documentation were easier to read and had more examples. The docs for [scikit-learn](https://scikit-learn.org/stable/index.html) and the [PyTorch tutorials](https://pytorch.org/tutorials/index.html)  are generally cited as excellent examples of documentation. 

1. [restructure docs for user-friendliness](https://github.com/MDAnalysis/mdanalysis/issues/1175): 
   1. introduction with examples (more like a tutorial)
   2. refactor docs away from how the source code is organised, into how the user interacts with the code (https://github.com/MDAnalysis/mdanalysis/pull/1827)
   2. API docs (similar to the current docs at https://www.mdanalysis.org/docs/)
   3. developer docs (notes for developers, can be technical/arcane)
2. improve tutorials
   - split https://www.mdanalysis.org/MDAnalysisTutorial/ into introductory and intermediate level and extend as necessary
   - add tutorials that include the notebooks from https://github.com/MDAnalysis/binder-notebook/tree/master/notebooks via the [nbsphinx](https://nbsphinx.readthedocs.io/en/0.4.2/) extension
3. short *Howto* mini-tutorials
   - developers need to identify a small number of "FAQ" cases that would make for good small self-contained Howto
   - examples
     - B-factor coloring
     - PDB file manipulation (e.g. adding ChainIDs)
     - selections with updating AtomGroups
     - trajectory conversion
     - RMSD analysis
     - RMSF analysis
     - dihedral analysis
4. more diagrams (pictures) on how different coordinate calculations are organised.
   - eg difference between distance_array and self_distance_array
   - how calc_bonds works
   - how periodic boundaries work
   - (time permitting) how specific analysis classes work, eg a hydrogen bond, rmsd etc..
