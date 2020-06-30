### Quality Control
---

The directory "raw-fastq" contains untrimmed fastq data. So first step is to clean the read data of adapter contamination and low quality bases. We will use the quality-control command, which is a wrapper for Illumiprocessor. To run this command we need to specify a directory with the raw reads and a csv file with adapters and barcode information, use "raw-fastq" and "sheet.csv".

uceasy quality-control raw-fastq/ sheet.csv
It will create the directory "clean-fastq" with the clean data.
