The CLI (Comand-Line Interface) has 3 sub-commands, **quality-control**, **assembly** and **alignment**. Each of then described at PHYLUCE's documentation at [Quality Control](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#clean-the-read-data), [Assembly](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#assemble-the-data) and [Finding UCE loci](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#finding-uce-loci).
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

### Alignment and Extraction of UCE

This is most of the steps described at [PHYLUCE's Tutorial](https://phyluce.readthedocs.io/en/latest/tutorial-one.html), all the commands were aggregated into the alignment command and you will need to provide the contigs directory at "assemblies/contigs", the set of UCE probes to use, which in this tutorial is Tetrapods-UCE-2.5Kv1 (probes.fasta) described as part of [Faircloth et al. 2012](http://doi.org/10.1093/sysbio/SYS004), and the completeness percentage of the [final data matrices](https://phyluce.readthedocs.io/en/latest/tutorial-one.html#final-data-matrices), we will also use the optional flags --incomplete-matrix and --internal-trimming.
```
$ uceasy alignment --incomplete-matrix --internal-trimming --percent 0.75 assemblies/contigs/ probes.fasta
```
All the data produced by the pipeline will be in the "alignments" directory.

Congratulations you just finished executing the UCEasy's phylogenomics pipeline 🎉.

