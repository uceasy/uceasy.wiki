The following commands represent how to do a tipical analysis and performing the same tasks using PHYLUCE and UCEasy.

## Command for quality control of raw reads

Illumiprocessor
```
illumiprocessor \
    --input raw-fastq/ \
    --output clean-fastq \
    --config illumiprocessor.conf \
    --cores 12
```
UCEasy
```
uceasy trim raw-fastq/ sheet.csv
```

## Command for assembly of samples

PHYLUCE
```
phyluce_assembly_assemblo_spades \
    --conf assembly.conf \
    --output assemblies \
    --cores 12
```
UCEasy
```
uceasy assemble clean-fastq/
```

## Commands for extraction and alignment of UCEs (PHYLUCE)

PHYLUCE
```
phyluce_assembly_match_contigs_to_probes
    --contigs assemblies/contigs \
    --probes probes.fasta \
    --output uce-search-results

phyluce_assembly_get_match_counts \ 
    --locus-db uce-search-results/probe.matches.sqlite \
    --taxon-list-config taxon-set.conf \
    --taxon-group 'all' \
    --incomplete-matrix \
    --output taxon-sets/all/all-taxa-incomplete.conf

phyluce_assembly_get_fastas_from_match_counts \
    --contigs assemblies/contigs \
    --locus-db uce-search-results/probe.matches.sqlite \
    --match-count-output all-taxa-incomplete.conf \
    --output all-taxa-incomplete.fasta \
    --incomplete-matrix all-taxa-incomplete.incomplete

phyluce_assembly_explode_get_fastas_file \
    --input all-taxa-incomplete.fasta \
    --output exploded-fastas \
    --by-taxon

phyluce_align_seqcap_align \
    --input all-taxa-incomplete.fasta \
    --output mafft-nexus-internal-trimmed \
    --taxa 4 \
    --aligner mafft \
    --cores 12 \
    --incomplete-matrix \
    --output-format fasta \
    --no-trim \
    --log-path log

# run gblocks trimming on the alignments
phyluce_align_get_gblocks_trimmed_alignments_from_untrimmed \
    --alignments mafft-nexus-internal-trimmed \
    --output mafft-nexus-internal-trimmed-gblocks \
    --cores 12 \
    --log log


# the integer following --taxa is the number of TOTAL taxa
# and I use "75p" to denote the 75% complete matrix
phyluce_align_get_only_loci_with_min_taxa \
    --alignments mafft-nexus-internal-trimmed-gblocks-clean \
    --taxa 4 \
    --percent 0.75 \
    --output mafft-nexus-internal-trimmed-gblocks-clean-75p \
    --cores 12 \
    --log-path log

# build the concatenated data matrix
phyluce_align_concatenate_alignments \
    --alignments mafft-nexus-internal-trimmed-gblocks-clean-75p \
    --output mafft-nexus-internal-trimmed-gblocks-clean-75p-raxml \
    --phylip \
    --log-path log
```

UCEasy
```
uceasy align \
    --incomplete-matrix \
    --internal-trimming \
    --percent 0.75 \
    assemblies/contigs/ \
    probes.fasta
```
