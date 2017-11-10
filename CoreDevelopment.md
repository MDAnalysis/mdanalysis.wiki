If you work on code in the core of MDAnalysis then a few additional rules apply in addition to the [general rules for contributing code](ContributingCode).

Basically we want to make sure that the new code does not break the existing one and that

  1. [Clone](https://github.com/MDAnalysis/mdanalysis#fork-destination-box) of the latest development branch on github.
  1. Pull the latest changes from the development branch.
  1. Merge your code into this branch.
  1. Push the changes to your public fork on github. Open a [Pull Request](https://help.github.com/articles/creating-a-pull-request/) so we can check your changes and test them.

When you open a pull request please consider the following:

  * Have you added [test cases](UnitTests) for your own code? Check that your tests pass with your changes (and fail without them).
  * Have you [added documentation](WritingDocumentation) (Python doc strings) that describe your new feature?
  * Have you updated the CHANGELOG (and AUTHORS when you're contributing your first commit)?
  * Have you committed changes in self-contained commits (ideally, one feature per commit) with a good, expressive log message that references any [Issues](http://issues.mdanalysis.org) that you've been working on?
