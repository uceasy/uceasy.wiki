## Installing PHYLUCE

:warning: Installing PHYLUCE 1.6* is necessary because UCEasy is a wrapper around it, also check out the installation guide at [PHYLUCE's documentation](https://phyluce.readthedocs.io/en/latest/installation.html).

For a quick setup, install [conda](https://docs.conda.io/en/latest/) and set up the conda channels with [bioconda](https://bioconda.github.io/).
```
$ conda config --add channels defaults
$ conda config --add channels bioconda
$ conda config --add channels conda-forge
```
Create a environment for PHYLUCE.
```
$ conda create -n phyluce
$ conda activate phyluce
```
And then install PHYLUCE.
```
$ conda install phyluce
```

## Installing UCEasy

__UCEasy__ can be installed from the official python package repository ([PyPI](https://pypi.org/project/uceasy/)).
```
$ pip install uceasy
```
For tarballs, see [releases](https://github.com/uceasy/uceasy/releases).
