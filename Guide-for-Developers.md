# Useful Links for Developing MDAnalysis #

*Searching*: GitHub does not provide a search for wikis itself (!) but you can install the [GitHub Wiki Search plugin](https://github.com/linyows/github-wiki-search) into your browser, which patches a search box into any GitHub wiki that you visit. Or use the *Search This Repository* functionality at the top of the page and look under the *Wiki* tab.

First read
* [Code of conduct](http://www.mdanalysis.org/pages/conduct/)
* [Style Guide](Style-Guide)

Then look at (in no particular order)
* [Setup Development Environment](Setup-Development-Environment)
* [Contributing code](ContributingCode)
* [Working on the MDAnalysis core](CoreDevelopment)
* [Distributed development with git](DistributedDevelopment)
* [Workflow and conventions](DevelopmentWorkflow)
* [Testing](UnitTests)
* [Source Code Management](Source)
* [Writing documentation](WritingDocumentation)
* [Trying the development branch](DevelopmentBranch)

## Developer docs:  ##
The [online docs (development branch)](http://www.mdanalysis.org/mdanalysis/) for the development branch are updated with every merge into develop. Check these docs (and make sure that your own documentation changes look ok). 

* Trajectory API
   * [Trajectory API](http://pythonhosted.org/MDAnalysis/documentation_pages/coordinates/init.html?highlight=trajectory%20api#trajectory-api)
   * [File formats](FileFormats)
* Topology API
   * [Writing a new topology reader](Writing-a-Topology-Reader)
   * [Guide to new topology format](Guide-to-new-Topology-format)
   * [Topology data structures](TopologyDataStructures)
   * **New Topology Docs** (since 0.16.0, aka "#363")
     * [changes in the new topology system](Issue363-Changes)
     * [Using TopologyAttributes](Working-with-TopologyAttributes)
* [MDAnalysis.analysis API](MDAnalysis.analysis-user-interface)
* [Extensions and Python 3](List-of-extensions)

For maintainers/release managers
* [Preparing a release](PreparingReleases)
* [Semantic Versioning](SemanticVersioning)



## Website and repository management ##
* [OAuth tokens for doc deployment](OAuth-tokens-for-doc-deployment)
* [Moving the Project to GitHub](MoveToGitHub)
