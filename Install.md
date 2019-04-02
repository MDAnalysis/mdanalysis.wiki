MDAnalysis is supported on Python 2.7.x and Python 3.4+ under
- **Linux**
- **Mac OS X**
- **Windows** (only Python 3.4+)

and the instructions below are for supported operating systems.

If you have questions with the installation, please ask on the [mdnalysis-discussion mailing list](http://groups.google.com/group/mdnalysis-discussion).

# Installing MDAnalysis #
## Anaconda
Install the current anaconda package according to the [conda docs](https://docs.continuum.io/anaconda/install):

```bash
conda install -c conda-forge mdanalysis mdanalysistests
```

## pip 
To install the latest stable release, use [pip](http://www.pip-installer.org/en/latest/index.html):
```bash
pip install MDAnalysis
```
(For Windows notes see [[MDAnalysis on Windows]].)
To run the test cases and examples, also install the [unit tests](UnitTests) (about 40 MiB in size):
```
pip install MDAnalysisTests
```


# Other ways to install #
* [Installing from binary packages](Installing-from-binary-packages)
* [Installing from source](Installing-from-source)

# Developers #
Read the [[Guide for Developers]], which includes special installation instructions.

There also special instructions for [[installing the development branch|DevelopmentBranch]], i.e., the *develop* branch where new features and bug fixes appear before they are officially released.


