By default, Prodigal produces one output file, which consists of gene coordinates and some metadata associated with each gene.  However, the program can produce four more output files at the user's request: protein translations (with the *-a* option), nucleotide sequences (with the *-d* option), a complete listing of all start/stop pairs along with score information (with the *-s* option), and a summary of statistical information about the genome or metagenome (with the *-w* option).  Below, we explain the output of each of these types of files.

* [Gene Coordinates](#gene-coordinates)
* [Protein Translations](#protein-translations)
* [Nucleotide Sequences](#nucleotide-sequences)
* [Starts File](#starts-file)
* [Summary Statistics](#summary-statistics)

#### Gene Coordinates

The *gene coordinates file* lists the location of each gene as well as some additional scoring information.  By default, Prodigal produces a [Genbank-like feature table](http://www.insdc.org/files/feature_table.html); however, the user can specify some other output types via the *-f* option:

```
  -f, --output_format:  Specify output format.
                          gbk:  Genbank-like format (Default)
                          gff:  GFF format
                          sqn:  Sequin feature table format
                          sco:  Simple coordinate output
```

The *gff* parameter produces [Generic Feature Format Version 3](http://www.sequenceontology.org/gff3.shtml) output.  The *sqn* parameter produces a [Sequin Feature Table format](http://www.ncbi.nlm.nih.gov/projects/Sequin/QuickGuide/sequin.htm#FeatureTableFormat), although the user will still have to fill in product information to have a "submission-ready" Sequin file.  The *sco* parameter produces [Simple Coordinate Output](http://tico.gobics.de/ioexamples.jsp), suitable if the user only desires gene coordinates and nothing else.

#### Protein Translations

#### Nucleotide Sequences

#### Starts File

#### Summary Statistics
