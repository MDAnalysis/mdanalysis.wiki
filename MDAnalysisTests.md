The **MDAnalysisTests** package contains the UnitTests that are used to check that MDAnalysis is performing to specifications. The package also contains real-life data files that we use to run many of the tests.

These tests are a very important part of MDAnalysis because by running them we can ensure that enhancements or bug fixes do not introduce new problems. Having a large test suite (more than 400 tests at the moment and growing) is a strength of MDAnalysis.

In order to run the UnitTests, **MDAnalysisTests** must be installed together with **MDAnalysis** itself. Although it is not required, any user who relies on the output from MDAnalysis for their own research is _strongly encouraged to install MDAnalysisTests_ and run the [[UnitTests]] in order to check that the installation was successful. This is _particularly important when using development versions from the [git source repository](Source)_ because these snapshots typically contain new features and code that is less well tested.

## Availability and installation ##

Simply install <a href='http://pypi.python.org/pypi/MDAnalysisTests'>MDAnalysisTests from PyPI</a> with <code>pip</code>:<br>
<pre><code>pip install MDAnalysisTests<br>
</code></pre>

## Running the tests ##
See [[UnitTests]].


