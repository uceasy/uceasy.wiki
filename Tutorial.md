### Installation

---

:speech_balloon: Since uceasy was built to perfectly work with any phyluce output at any stage of a phylogenomic analysis, you must have PHYLUCE installed. 

:warning: Make sure you have a working installation of PHYLUCE, check out the installation guide at [PHYLUCE's documentation](https://phyluce.readthedocs.io/en/latest/installation.html).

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
---

We provide binaries for Linux statically linked against [musl libc](https://musl.libc.org/), they were created using [PyOxidizer](https://github.com/indygreg/PyOxidizer), download it from the latest [release](https://github.com/uceasy/uceasy/releases/latest). If you prefer __UCEasy__ is also available at [PyPI](https://pypi.org/project/uceasy/).
```
$ pip install uceasy
```

# Quick Start

The CLI (Comand-Line Interface) has 3 sub-commands, **quality-control**, **assembly** and **phylogenomics**. Each of then described at PHYLUCE's documentation at [Quality Control](https://phyluce.readthedocs.io/en/latest/quality-control.html), [Assembly](https://phyluce.readthedocs.io/en/latest/assembly.html) and [UCE Phylogenomics](https://phyluce.readthedocs.io/en/latest/uce-processing.html).
If you are coming from PHYLUCE most of the options should be pretty familiar, but UCEasy tries to choose default values whenever possible, making it easier to execute the pipeline.

Create a directory for this tutorial and download the data from figshare.
```
$ mkdir uceasy-tutorial
$ cd uceasy-tutorial

<<<<<<< HEAD
# download and extract the data for this tutorial
wget -O tutorial.tar.gz https://ndownloader.figshare.com/files/23456207
tar -xf tutorial.tar.gz
=======
# download and extract the data from the file "tutorial.zip"
$wget -O tutorial.zip https://ndownloader.figshare.com/articles/1284521/versions/1
$ unzip tutorial.zip
>>>>>>> rominaWiki-branch
```

### Quality Control

The directory "raw-fastq" contains untrimmed fastq data. So first step is to clean the read data of adapter contamination and low quality bases. We will use the quality-control command, which is a wrapper for [Illumiprocessor](https://github.com/faircloth-lab/illumiprocessor/). To run this command we need to specify a directory with the raw reads and a csv file with adapters and barcode information, use "raw-fastq" and "sheet.csv".
```
$ uceasy quality-control raw-fastq/ sheet.csv
```
It will create the directory "clean-fastq" with the clean data.

### Assembly

UCEasy has two options for assembly, [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) and [SPades](https://github.com/ablab/spades). You can choose either of them using the --assembler flag but the default is SPades because it works better and Trinity might not always work as expected. For the assembly command, provide the "clean-fastq" directory obtained in the previous step.
```
$ uceasy assembly clean-fastq/
```
It will create the directory "assemblies" and the contigs at "assemblies/contigs".

__NOTE: By default, the commands use all CPU threads available but you can specify it with the --threads flag.__

### Phylogenomics

This is the pipeline at [UCE Phylogenomics](https://phyluce.readthedocs.io/en/latest/tutorial-one.html), all the steps were aggregated into the phylogenomics command and you will need to provide the contigs directory at "assemblies/contigs", the set of UCE probes to use, which in this tutorial is Tetrapods-UCE-2.5Kv1 (probes.fasta) described as part of [Faircloth et al. 2012](http://doi.org/10.1093/sysbio/SYS004), and the completeness percentage of the [final data matrices](https://phyluce.readthedocs.io/en/latest/tutorial-one.html#final-data-matrices), we will also use the optional flags --incomplete-matrix and --internal-trimming.
```
$ uceasy phylogenomics --incomplete-matrix --internal-trimming --percent 0.75 assemblies/contigs/ probes.fasta
```
All the data produced by the pipeline will be in the "alignments" directory.

Congratulations you just finished executing the Uceasy's phylogenomics pipeline 🎉.

