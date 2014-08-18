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

For each individual sequence in the FASTA input file, Prodigal produces a header containing a semicolon-delimited string with information about that sequence and how it was analyzed.  In Genbank format, this is placed on a "DEFINITION" line.  In GFF3, this information is separated into two comment lines.

Sample Genbank header:
```
DEFINITION  seqnum=1;seqlen=4639675;seqhdr="NC_000913 # Escherichia coli str. K-12 substr. MG1655, complete
 genome.";version=Prodigal.v2.60;run_type=Single;model="Ab initio";gc_cont=50.79;transl_table=11;uses_sd=1
```

Sample GFF3 header:
```
##gff-version  3
# Sequence Data: seqnum=1;seqlen=4639675;seqhdr="NC_000913 # Escherichia coli str. K-12 substr. MG1655, com
plete genome."
# Model Data: version=Prodigal.v3.0.0-devel.1.0;run_type=Normal;model="Ab initio";gc_cont=50.79;transl_tabl
e=11;uses_sd=1
```

The fields in this header are as follows:
* **seqnum**: An ordinal ID for this sequence, beginning at 1.
* **seqlen**: Number of bases in the sequence.
* **seqhdr**: The entire FASTA header line.
* **version**: Version of Prodigal uses to analyze this sequence.
* **run_type**: "Ab initio" for normal mode, "Anonymous" for anonymous mode.
* **model** *(Anonymous mode only)*: Information about the preset training file used to analyze the sequence.
* **gc_cont**: % GC content of the sequence. 
* **transl_table**: The genetic code used to analyze the sequence.
* **uses_sd**: Set to 1 if Prodigal used its default RBS finder, 0 if it scanned for other motifs.

In addition to the strand (as specified by the "+/-" tag in GFF, or by the "complement" keyword indicating reverse strand in Genbank formats) and gene boundaries, Prodigal produces a semicolon-delimited string with scoring and statistical information about each gene.

#### Protein Translations

#### Nucleotide Sequences

#### Starts File

#### Summary Statistics
