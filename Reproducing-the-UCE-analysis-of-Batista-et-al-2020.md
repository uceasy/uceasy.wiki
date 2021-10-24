# Phylogenomics and biogeography of the world’s thrushes (Aves, Turdus): new evidence for a more parsimonious evolutionary history

__UPDATED: 2021-10-23. UCEasy v0.4, PHYLUCE 1.6.8.__

This documents describes step-by-step how to reproduce the UCE analysis presented at the work of [Batista et al. 2020](http://dx.doi.org/10.1098/rspb.2019.2400). For pre-processing of UCE data, the original study used PHYLUCE exclusively but here we'll demostrate how you can use UCEasy to accomplish the same task.

It is assumed you already have a working installation of both UCEasy and PHYLUCE, if not check out the [Installation](https://github.com/uceasy/uceasy/wiki/Installation) page. A machine with at least 16GB of RAM, 12 processor units and Debian 11 ("bullseye") is recommended (Other linux distributions might also work but are not tested as extensively), be aware it might take somewhere between 2-3 days to complete. 

# Download the raw sequence data

We first download all DNA sequence data produced, freely available at NCBI Sequence Read Archive (SRA) under the BioProject accession PRJNA574741. For this, it is necessary to have the sra-toolkit installed, use your prefered method of installation like from Debian's apt package manager or Anaconda using the bioconda repository.
```
# apt install sra-toolkit
or
$ conda install -c bioconda sra-toolkit
```

After installing it, use the "prefetch" utility and the accession number for the reads (PRJNA574741) to download it. You can also create a destination directory, here I'll call it "SRA".
```
$ mkdir SRA
$ prefetch --output-directory SRA/ PRJNA574741
```

After that your SRA directory should look like this:
```
SRA
├── SRR10240647
│   └── SRR10240647.sra
├── SRR10240648
│   └── SRR10240648.sra
├── SRR10240649
│   └── SRR10240649.sra
...
├── SRR10240653
│   └── SRR10240653.sra
├── SRR10240654
│   └── SRR10240654.sra
└── SRR10240655
    └── SRR10240655.sra
```

## Convert to the fastq format

To convert the \*.sra files into the fastq format, use the "fasterq-dump" utility from the sra-toolkit, we'll dump it into the new "raw-fastq" folder. Compress the \*.fastq files using gzip (or pigz).
```
$ mkdir raw-fastq
$ fasterq-dump -O raw-fastq/ SRA/*
$ gzip raw-fastq/*
```

The raw-fastq folder should look like this:
```
raw-fastq/
├── SRR10240647_1.fastq.gz
├── SRR10240647_2.fastq.gz
├── SRR10240648_1.fastq.gz
├── SRR10240648_2.fastq.gz
...
├── SRR10240649_1.fastq.gz
├── SRR10240649_2.fastq.gz
├── SRR10240650_1.fastq.gz
└── SRR10240650_2.fastq.gz
```

# Quality Control

Download the CSV file required for UCEasy's trim command.
```
$ wget -O uceasy-trim-sheet.csv https://figshare.com/ndownloader/files/31171222
```
Our samples uses a different pattern for the reads 1 and 2 (\_1.fastq.gz and \_2.fastq.gz) so we need to specify it to UCEasy through the arguments --r1-pattern and --r2-pattern (or --r1, --r2 for short). It is a good practice to create a directory for storing the logs of programs, we'll call it "logs". Finally, the clean reads will go into the "clean-fastq" directory.
```
$ mkdir logs
$ uceasy trim --r1 _1.fastq.gz --r2 _2.fastq.gz -o clean-fastq -l logs/ raw-fastq/ uceasy-trim-sheet.csv

```

# Assembly

## Building SPAdes from source (Optional)

SPAdes already comes with the PHYLUCE installation, but I always have some issues with bioconda binaries (Segmentation faults..), building SPAdes takes a reasonable time but doing it might also save some time later on. The SPAdes devs also provide [pre-built binaries](https://github.com/ablab/spades/releases/) for **Ubuntu** but I also don't recommend those.

Before building SPAdes, be sure to have the following dependecies installed on your system:

-   g++ (version 5.3.1 or higher)
-   cmake (version 3.5 or higher)
-   zlib
-   bzip2

On Debian this would be:
```
# apt install g++ cmake zlib1g-dev libbz2-dev
```

We'll use SPAdes version 3.12.0. Download the source code and build it.
```
$ wget https://github.com/ablab/spades/releases/download/v3.12.0/SPAdes-3.12.0.tar.gz
$ tar xf SPAdes-3.12.0.tar.gz
$ cd SPAdes-3.12.0/
$ ./spades_compile.sh
```

Now we have a working installation of SPAdes under the SPAdes-3.12.0/ directory, now we need to tell PHYLUCE to use it.

## Configuring PHYLUCE for assembly

PHYLUCE provides a configuration file called "phyluce.conf", it resides inside the Anaconda installation folder (miniconda3 for example).
To find if type ```find -iname phyluce.conf``` and it will show something like this:
```
./\<some-path\>/miniconda3/envs/phyluce/config/phyluce.conf
./\<some-path\>/miniconda3/pkgs/phyluce-1.6.8-py_0/config/phyluce.conf
```
Now open **the one under the miniconda3/envs/ directory** using a text editor (like nano or vi) and you'll see something like this.
```
[binaries]
abyss:$CONDA/bin/ABYSS
abyss-pe:$CONDA/bin/abyss-pe
bcftools:$CONDA/bin/bcftools
...
spades:$CONDA/bin/spades.py
trimal:$CONDA/bin/trimal
trinity:$CONDA/bin/Trinity

#----------------
#    Advanced
#----------------

[headers]
trinity:comp\d+_c\d+_seq\d+|c\d+_g\d+_i\d+|TR\d+\|c\d+_g\d+_i\d+|TRINITY_DN\d+_c\d+_g\d+_i\d+
velvet:node_\d+
abyss:node_\d+
idba:contig-\d+_\d+
spades:NODE_\d+_length_\d+_cov_\d+.\d+

[trinity]
max_memory:8G
kmer_coverage:2

[spades]
max_memory:4
cov_cutoff:5
```
Now, go to the ```[spades]``` section and set the max_memory parameter to at least 12, this is the amount of RAM spades can use, you can change it to an appropriate value according to your machine.

NOTE: This is already [fixed](https://github.com/faircloth-lab/phyluce/commit/a89d7fedafd7ca798ec8084b7e8ac89e8a78f7a0) in PHYLUCE 1.7, but UCEasy does not support it yet.

If you built SPAdes from source, change the location of the binary to point to your SPAdes-3.12.0/ folder.
So the line containing ```spades:$CONDA/bin/spades.py``` **assuming the SPAdes-3.12.0/ folder is in your home directory** should be replaced by ```spades:~/SPAdes-3.12.0/spades.py```.
If SPAdes-3.12.0/ is elsewhere, put the full path to it. eg. ```spades:/<path>/<to>/<spades>/<folder>/SPAdes-3.12.0/spades.py```.

Now you can save and close the phyluce.conf file.

## Actually doing the Assembly

Simply type the following:
```
uceasy assemble -l logs clean-fastq/
```
UCEasy will create the "assembly.conf" file and use it to execute the the assembly script from PHYLUCE. The final contigs will be in the "spades-assemblies/contigs" directory. The files are symbolic links to the actual contigs.
```
spades-assemblies/contigs/
├── SRR10240647.contigs.fasta -> ../SRR10240647_spades/contigs.fasta
├── SRR10240648.contigs.fasta -> ../SRR10240648_spades/contigs.fasta
├── SRR10240649.contigs.fasta -> ../SRR10240649_spades/contigs.fasta
...
├── SRR10240759.contigs.fasta -> ../SRR10240759_spades/contigs.fasta
├── SRR10240760.contigs.fasta -> ../SRR10240760_spades/contigs.fasta
└── SRR10240761.contigs.fasta -> ../SRR10240761_spades/contigs.fasta
```

# Extraction and Alignment of UCEs

Download the Tetrapods-UCE-2.5Kv probe set
```
wget https://github.com/faircloth-lab/uce-probe-sets/blob/master/uce-2.5k-probe-set/uce-2.5k-probes.fasta
```

For the final step we are going to produce a matrix with 75% completeness and a second one with 85%.
```
$ uceasy align -l logs -o 75p-alignments -i -p 0.75 --phylip spades-assemblies/contigs uce-2.5k-probes.fasta
$ uceasy align -l logs -o 85p-alignments -i -p 0.85 --phylip spades-assemblies/contigs uce-2.5k-probes.fasta
```

The final concatenated matrices will be in the "75p-alignments/alinments-raxml" and "85p-alignments/alinments-raxml" folders.

Congratulations you just finished reproducing the work of [Batista et al. 2020](http://dx.doi.org/10.1098/rspb.2019.2400)!