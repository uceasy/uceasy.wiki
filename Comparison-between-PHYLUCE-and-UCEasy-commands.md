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



