***

**THIS WIKI IS ALMOST CERTAINLY OUTDATED and most content remains here for historical reasons. Some content is here because we haven't found a better place. IF YOU WANT TO CONTRIBUTE TO MDANALYSIS, START BY READING THE [Contributor Guide](https://userguide.mdanalysis.org/stable/contributing.html) in the User Guide INSTEAD OF READING THE WIKI.**

***


# Useful Links for Developing MDAnalysis #

*Searching*: *Search This Repository* functionality at the top of the page and look under the *Wiki* tab. Alternatively, you can install the [GitHub Wiki Search plugin](https://github.com/linyows/github-wiki-search) into your browser, which patches a search box into any GitHub wiki that you visit. 

First read
* [Code of conduct](http://www.mdanalysis.org/pages/conduct/)
* [Style Guide](Style-Guide)

Then look at (in no particular order)
* [Setup Development Environment](Setup-Development-Environment)
* [Contributing code](ContributingCode)
* [Testing](UnitTests)
* [Writing documentation](WritingDocumentation)

## Developer docs  ##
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


For maintainers/release managers
* [Preparing a release](PreparingReleases)
* [Semantic Versioning](SemanticVersioning)

## Continuous integration
* Summary of our current [continuous integration strategy](CI strategy)

Notes on configuring our CI providers.
* [GitHub actions](GitHub-Actions)
* [Azure](Azure)

## Website and repository management ##
* [OAuth tokens for doc deployment](OAuth-tokens-for-doc-deployment)
* [Moving the Project to GitHub](MoveToGitHub)

## Benchmarking and Performance ##
* [benchmark with `asv` (wiki)](https://github.com/MDAnalysis/benchmarks/wiki)
