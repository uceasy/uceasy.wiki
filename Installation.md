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

We provide binaries for Linux statically linked against [musl libc](https://musl.libc.org/), they were created using [PyOxidizer](https://github.com/indygreg/PyOxidizer), download it from the latest [release](https://github.com/uceasy/uceasy/releases/latest). (Recommended)

If you prefer __UCEasy__ is also available at [PyPI](https://pypi.org/project/uceasy/).
```
$ pip install uceasy
```
