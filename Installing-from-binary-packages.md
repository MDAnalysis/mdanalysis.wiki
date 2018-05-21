For some platforms, MDAnalysis can be installed directly in pre-compiled form. (If no pre-compiled packages are available, please see [installing MDAnalysis from source](Install).)

# Anaconda
* *Fully supported, since 0.15.0*
* Currently only Linux 64 bit supported.
* Python 3.4+ (since 0.17.0) and Python 2.7 supported (Linux and macOS)

Install the current anaconda package according to the [conda docs](https://docs.continuum.io/anaconda/install). Users can either install by one step:

```bash
conda install -c https://conda.anaconda.org/conda-forge mdanalysis
```

Or two steps, first add the conda-forge anaconda channel, (this has to be done once):

```bash
conda config --add channels conda-forge
```

Then install MDAnalysis
```bash
conda install mdanalysis
```
Update MDAnalysis
```bash
conda update mdanalysis
```


# Distributions
Some [third-party repositories](Downloads#binary-distributions) might have binary packages of MDAnalysis but we are not currently making any distribution-specific binary packages available. 

(If you are package maintainer for a distribution and you want your distribution listed here, please [/MDAnalysis/mdanalysis/issues](raise an issue) to notify us and provide information and links to the distribution and the MDAnalysis package itself.)


