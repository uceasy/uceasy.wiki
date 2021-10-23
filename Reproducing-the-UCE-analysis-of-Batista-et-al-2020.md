# Phylogenomics and biogeography of the world’s thrushes (Aves, Turdus): new evidence for a more parsimonious evolutionary history

__UPDATED: 2021-10-23. UCEasy v0.4, PHYLUCE 1.6.8.___

This documents describes step-by-step how to reproduce the UCE analysis presented at the work of [Batista et al. 2020](http://dx.doi.org/10.1098/rspb.2019.2400). For pre-processing of UCE data, the original study used PHYLUCE exclusively but this document will demostrate how you can use UCEasy to accomplish the same task.

It is assumed you already have a working installation of both UCEasy and PHYLUCE, if not check out the [Installation](https://github.com/uceasy/uceasy/wiki/Installation) page. A machine with at least 16GB of RAM, 12 processor units and Ubuntu 20.04 LTS is recommended (Other linux distributions might also work but are not tested as extensively), be aware it might take somewhere between 2-3 days to complete. 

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

