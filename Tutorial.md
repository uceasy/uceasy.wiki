The CLI (Comand-Line Interface) has 3 sub-commands:
```
$ uceasy trim
$ uceasy assemble
$ uceasy align
```
They were designed according to the PHYLUCE's documentation at [Quality Control](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#clean-the-read-data), [Assembly](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#assemble-the-data) and [Aligning UCE loci](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#aligning-uce-loci). Also check out the ```--help``` command of each of them. eg. ```uceasy trim --help```.

A UCEasy command has the following structure:
```
$ uceasy align --internal-trimming --percent 95 assemblies/contigs/ probes.fasta
```

```uceasy``` the name of the program.

```align``` a sub-command.

```--internal-trimming``` a flag, an argument without a value.

```--percent 95``` an argument with an associated value.

```asemblies/contigs/``` and ```probes.fasta``` positional arguments, file or directory on a determinated position in the command.

This is what typing ```uceasy align --help``` says:

```Usage: uceasy align [OPTIONS] CONTIGS PROBES```

```[OPTIONS]``` can be either flags or arguments with values, positional arguments are always in the end.

If you are coming from PHYLUCE most of the options should be pretty familiar, but UCEasy tries to choose default values whenever possible, making it easier to execute the pipeline.

Create a directory for this tutorial
```
$ mkdir uceasy-tutorial
$ cd uceasy-tutorial
```
Download and extract the tutorial required data
```
$ wget -O tutorial.tar.gz https://ndownloader.figshare.com/files/23456207
$ tar -xf tutorial.tar.gz
```

### Quality Control

The directory "raw-fastq" contains untrimmed fastq data. So first step is to clean the read data of adapter contamination and low quality bases. We will use the ```trim``` command, which is a wrapper for [Illumiprocessor](https://github.com/faircloth-lab/illumiprocessor/). To run this command we need to specify a directory with the raw reads and a csv file with adapters and barcode information, use "raw-fastq" and "sheet.csv". To know more about the CSV file check out the [Creating the CSV file](Creating-the-CSV-file) page.
```
$ uceasy trim raw-fastq/ sheet.csv
```
It will create the directory "clean-fastq" with the clean reads.

### Assembly

UCEasy has four options for assembly, [SPades](https://github.com/ablab/spades), [Trinity](https://github.com/trinityrnaseq/trinityrnaseq), [Velvet](https://github.com/dzerbino/velvet) and [ABySS](https://github.com/bcgsc/abyss). You can choose either of them by using the --assembler flag but the default is SPades because it works better in most cases. For the assembly command, provide the "clean-fastq" directory obtained in the previous step.
```
$ uceasy assemble clean-fastq/
```
It will create the directory "spades-assemblies" and the contigs at "spades-assemblies/contigs" if SPAdes was the assembler you chose (it will follow the form \<assembler\>-assemblies).

__NOTE: By default, the commands use all CPU threads available but you can specify it with the --threads flag.__

### Alignment and Extraction of UCE loci

This is the pipeline at [Aligning UCE loci](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#aligning-uce-loci), all the steps were aggregated into the ```align``` command and you will need to provide the contigs directory at "assemblies/contigs", the set of UCE probes to use, which in this tutorial is Tetrapods-UCE-2.5Kv1 (probes.fasta, also available at https://github.com/faircloth-lab/uce-probe-sets) described by [Faircloth et al. 2012](http://doi.org/10.1093/sysbio/SYS004), and the completeness percentage of the [final data matrices](https://phyluce.readthedocs.io/en/latest/tutorial-one.html#final-data-matrices) (75% by default).
```
$ uceasy align assemblies/contigs/ probes.fasta
```

By default UCEasy does [Edge trimming](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#edge-trimming) but if you want [Internal trimming](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#internal-trimming) this can be done using the --internal-trimming flag. If you don't know what it means, please read PHYLUCE's documentation. In this example we'll also specify 95% of completeness for the final concatenated matrix.
```
$ uceasy align --internal-trimming --percent 95 assemblies/contigs/ probes.fasta
```

All the data produced in this step will be in the "alignments" directory.

Congratulations you just finished executing the UCEasy's phylogenomics pipeline 🎉.

