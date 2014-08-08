Prodigal provides support for two major types of gene prediction.

* *Normal*, in which Prodigal takes the sequence you provide it, studies it, learns its properties, and then predicts genes based on those properties.
* *Anonymous*, in which Prodigal applies pre-calculated training files to the provided input sequence and predicts genes based on the best results.

Which of these two methods is right for your sequence depends on what type of data set you are analyzing.  Normal mode should be used whenever you have sufficient data for Prodigal to train on (100kb+ for good 3' predictions, 500kb+ for good 5' predictions).  Anonymous mode should be used on metagenomic data sets, or on sequences too short to provide good training data.

**Normal mode** should be used on finished genomes, reasonably quality draft genomes, and big viruses.
**Anonymous mode** should be used on metagenomes, low quality draft genomes, small viruses, and small plasmids.


### High Quality Genomes

We define a high quality genome to be any bacterial or archaeal genome with a substantial number of bases (500,000+bp) contained in a small number of contigs.  Ideally, there should be at least one contig of 100,000bp or greater, which should prove sufficient for Prodigal to predict the 3' ends of genes correctly.  500,000bp of sequence is ideal to predict the start sites accurately.

Provided the above conditions are met, Prodigal can be run with its default options.

```bash
$ prodigal -i my.genome.fna -o gene.coords.gbk -a protein.translations.faa
```

The *-i* option specifies the input file, the *-o* option specifies the output file (gene coordinates), and the *-a* option specifies where to write the protein translations.

By default, Prodigal reads from stdin and writes to stdout, so the following also works:

```bash
$ prodigal -a protein.translations.faa < my.genome.fna > gene.coords.gbk
```

Even if the genome is in mostly small contigs, provided the average contig length is 5000bp or greater, and you have 500,000bp+ total sequence, Prodigal should work fine with default parameters.

**TIP**: You should never run Prodigal this way on a FASTA file containing sequences from more than a single genome (unless they are closely related, such as all *E.* *colis*.  Prodigal expects to learn the properties of a single genome (or set of closely related genomes), and it will become horribly confused if asked to train on a data set containing multiple genomes with differing properties.
 
### Draft Genomes

### Metagenomes

### Other Types of Sequences

#### Plasmids

#### Viruses
