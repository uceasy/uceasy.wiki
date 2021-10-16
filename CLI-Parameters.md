# Quality Control
```-j, --threads INTEGER   ``` 


Number of threads to use. (default: all available)


```-m, --min-len INTEGER   ``` 


The minimum length of reads to keep. (default: 40)


```-l, --log-dir TEXT      ``` 


Directory to save logs.


```-o, --output TEXT       ``` 


Output directory. (default: clean-fastq)


```--r1-pattern, --r1 TEXT ``` 


An optional regex pattern to find R1 reads.


```--r2-pattern, --r2 TEXT ``` 


An optional regex pattern to find R2 reads.


```-p, --phred64           ``` 


Use phred64 for fastq encoding. (default: phred33)


```--single-end, --se      ``` 


Single-end reads.


```--single-index, --si    ``` 


Single-indexed for barcodes.


```-n, --no-merge          ``` 


When trimming PE reads, do not merge singleton files.


```-t, --tracking-file TEXT``` 


Provenance tracking file.


```-h, --help              ``` 


Show this message and exit.


# Assembly
```-a, --assembler TEXT      ``` 

Assembler program to use. Available: spades, trinity, velvet and abyss. (default: spades)


```-c, --config TEXT         ``` 

Custom configuration file containing the reads to assemble.


```-k, --kmer TEXT           ``` 

The kmer value to use.


```-l, --log-dir TEXT        ``` 

Directory to save logs.


```-j, --threads INTEGER     ``` 

Number of computer threads to use. (default: all available)


```-o, --output TEXT         ``` 

Output directory. (default: assemblies)


```-n, --no-clean            ``` 

Do not clean intermediate files.


```-s, --subfolder TEXT      ``` 

A subdirectory, below the level of the group, containing the reads.


```-t, --tracking-file TEXT  ``` 

Provenance tracking file.


```--abyss-se                ``` 

Use only abyss-se.


```--min-kmer-cov TEXT       ``` 

Sensitivity for reconstructing lowly expressed transcripts. (trinity only)


```-h, --help                ``` 

Show this message and exit.


# Alignment
```-a, --aligner TEXT        ``` 


Aligner program to use. Available: mafft, muscle. (default: mafft)


```-c, --charsets            ``` 


Use charsets.


```-j, --threads INTEGER     ``` 


Number of computer threads to use. (default: all available)


```-o, --output TEXT         ``` 


Output directory. (default: alignments)


```--incomplete-matrix       ``` 


Generate an incomplete matrix of data.


```-i, --internal-trimming   ``` 


Internally trim the alignments. (default: edge trimming)


```-l, --log-dir TEXT        ``` 


Directory to save logs.


```-r, --regex TEXT          ``` 


A regular expression to apply to the probe names for replacement.


```-p, --percent FLOAT       ``` 


The percent of taxa to require (default: 0.75)


```-t, --tracking-file TEXT  ``` 


Provenance tracking file.


```--phylip                  ``` 


Use phylip format for the final concatenated data.


```-h, --help                ``` 


Show this message and exit.


