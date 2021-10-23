### Alignment and Extraction of UCEs

This is most of the steps described at [PHYLUCE's Tutorial](https://phyluce.readthedocs.io/en/latest/tutorial-one.html), all the commands were aggregated into the alignment command and you will need to provide the contigs directory at "assemblies/contigs", the set of UCE probes to use, which in this example is Tetrapods-UCE-2.5Kv1 (probes.fasta) described as part of [Faircloth et al. 2012](http://doi.org/10.1093/sysbio/SYS004), and the completeness percentage of the [final data matrices](https://phyluce.readthedocs.io/en/latest/tutorials/tutorial-1.html#final-data-matrices), we will also use the optional flags --incomplete-matrix and --internal-trimming.
```
$ uceasy alignment --incomplete-matrix --internal-trimming --percent 0.75 assemblies/contigs/ probes.fasta
```
All the data produced by the pipeline will be in the "alignments" directory.
