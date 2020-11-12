### Assembly

UCEasy has two options for assembly, [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) and [SPades](https://github.com/ablab/spades). The default is SPades because it usually works better and Trinity might not always work as expected. Those two should cover most use cases. For the assembly command, provide a directory with the trimmed fastq files obtained in the [Quality-Control](QualityControl-Uceasy) step. We are gonna call it ```clean-fastq``` for now.

```
$ uceasy assembly clean-fastq/
```
Running this command will create the directories ```assemblies``` and ```assemblies/contigs``` with the actual contigs.
Note that the assembler to use wasn't specified, that's because SPades is the default, but you can specify it explicitly with the ```--assembler``` flag, or ```-a``` for short. The options are ```spades``` or ```trinity```. Also, to not overwrite the ```assemblies``` directory you can give it an arbitrary name with the ```--output``` flag.

```
$ uceasy assembly --ouput assemblies-trinity --assembler trinity clean-fastq/
```

__NOTE: By default, the commands use all CPU threads available but you can specify it with the --threads flag.__