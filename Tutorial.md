## Installation

We provide binaries for Linux statically linked against [musl libc](https://musl.libc.org/), they were created using [PyOxidizer](https://github.com/indygreg/PyOxidizer), download it from the latest [release](https://github.com/uceasy/uceasy/releases/latest). If you prefer __UCEasy__ is also available at [PyPI](https://pypi.org/project/uceasy/).
```
pip install uceasy
```

Make sure you have a working installation of PHYLUCE, check out the installation guide at [PHYLUCE's documentation](https://phyluce.readthedocs.io/en/latest/installation.html).


For a quick setup, install [conda](https://docs.conda.io/en/latest/) and set up the conda channels with [bioconda](https://bioconda.github.io/).
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
Create a environment for PHYLUCE.
```
conda create -n phyluce
conda activate phyluce
```
And then install PHYLUCE.
```
conda install phyluce
```

## Basic usage

The CLI has 3 sub-commands, quality-control, assembly and phylogenomics. Each of then described at PHYLUCE's documentation at [Quality Control](https://phyluce.readthedocs.io/en/latest/quality-control.html), [Assembly](https://phyluce.readthedocs.io/en/latest/assembly.html) and [UCE Phylogenomics](https://phyluce.readthedocs.io/en/latest/uce-processing.html).
If you are coming from PHYLUCE most of the CLI options should be pretty familiar, but UCEasy tried to choose default values whenever possible, making it easier to execute the pipeline. This is the help message:
```
Usage: uceasy [OPTIONS] COMMAND [ARGS]...

  A unified CLI for the PHYLUCE software package.

Options:
  --version   Show the version and exit.
  -h, --help  Show this message and exit.

Commands:
  assembly         Run assembly with spades or trinity.
  phylogenomics
  quality-control  Run quality control with illumiprocessor.
```
## WIP

