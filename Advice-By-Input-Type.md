#### Finished Genomes

We define a *finished genome* to be a genome where each chromosome or plasmid is in one contig, and there are no runs of N's (gaps).

Finished genomes should be run in [Normal Mode](https://www.github.com/hyattpd/Prodigal/wiki/Gene-Prediction-Modes#normal-mode).

For genomes where you are sure the first and last bases of the sequence(s) do not fall inside a gene, you should consider the *-c* option.

```
   -c, --closed:         Closed ends.  Do not allow partial genes
                        at edges of sequence.
```

If the genome consists of multiple chromosomes, you can analyze them together or separately.  Chromosomes should only be separated if (1) each chromosome is at least 500kb, and (2) you have reason to believe the chromosomes are quite different in terms of GC content, RBS motif usage, and other parameters.

Plasmids are trickier, and it isn't clear what the best approach is.  They can either be included alongside the chromosomes (in which case Prodigal will train on the chromosomes and plasmids together), or you can analyze them separately, [as discussed below](#plasmids-viruses-and-other-short-sequences).  Your decision should be guided again by whether or not the plasmid is similar or different to the rest of the genome.

#### Draft Genomes

#### Metagenomes

#### Alternate Genetic Codes

#### Organisms with Gene Decay

#### Plasmids, Viruses, and Other Short Sequences