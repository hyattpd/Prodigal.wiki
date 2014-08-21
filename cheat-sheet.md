#### Short and Long Options

Prodigal supports both long and short options.  These four commands are all equivalent:

```bash
$ prodigal -i sequence.fna -o genes.gff -f gff
$ prodigal -isequence.fna -ogenes.gff -fgff
$ prodigal --input_file sequence.fna --output_file genes.gff --output_format gff
$ prodigal --input_file=sequence.fna --output_file=genes.gff --output_format=gff
```

> _**Prodigal 2.x**_: Older versions of Prodigal only support short options, and there must be a space between the option and its parameter.

#### 