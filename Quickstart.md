# Overview
The nimble workflow consists of three main steps:

1. Generate a reference library from .fasta or .csv reference sequence data.
2. Align reads to the reference library using .fastq.gz or .bam input files.
3. Generate a summarized output suitable for downstream analysis, such as integration with Seurat.

This guide will walk through a basic example using default settings. The syntax assumes that you've installed using Python and pip. If you're using docker, replace the `python -m nimble` at the beginning of each line with `docker run ghcr.io/bimberlab/nimble:latest`.

# Usage
## 1. Generate a Reference Library
Before aligning reads, you must first generate a nimble library. This library serves as the reference against which sequencing reads will be aligned.

To create a library, use the following command:

`python -m nimble generate --file reference.fasta --output_path library.json`

- `--file`: Input reference sequences in FASTA format.
- `--output_path`: Output file storing the reference library in nimble's format.

Alternatively, if you have a CSV file with "name" and "sequence" columns, use:

`python -m nimble generate --file reference.csv --output_path library.json`

Or, if your CSV file lacks the "sequence" column but contains metadata for the FASTA file, corresponding row-by-row, you can provide both:

`python -m nimble generate --file reference.fasta --opt-file reference.csv --output_path library.json`

The output file format is a .json file containing your sequence data, any additional metadata provided via the optional .csv file, and a set of configuration parameters dictating how nimble should go about aligning the file. These parameters have defaults set for a fairly lenient alignment. For more information about the configuration options, see the [library file format](https://github.com/BimberLab/nimble/wiki/Library-Format-Specification) documentation.

## 2. Align Reads to the Reference Library
Once you have a nimble library, you can align your sequencing data.

`python -m nimble align -r library.json -i input.fastq.gz -o results.tsv`

For paired-end data:

`python -m nimble align -r library.json -i input_R1.fastq.gz input_R2.fastq.gz -o results.tsv`

For 10x BAM files (either R1-only or R1 and R2):

`python -m nimble align -r library.json -i input.bam -o results.tsv`

* `-r`: The reference library file generated in the previous step.
* `-i`: The input sequencing reads (can be single or paired FASTQ, or a BAM file).
* `-o`: The output alignment results.

The output file format contains the name of each read/read-pair that passed alignment. If the input was a 10x .bam file, it also contains every other read in the UMI, regardless of whether they passed alignment or not. In the case of a .bam file, a large collection of BAM flags also get written. Visit the [output file format](https://github.com/BimberLab/nimble/wiki/Output-File-Format) documentation for more information.

## 3. Generate a feature-by-cell matrix
Many scRNA-seq packages like Seurat expect count quantifications to be in a feature-by-cell matrix, which can be generated with the report command:

`python -m nimble report -i results.tsv -o summary.tsv`
* `-i`: The output from the alignment step.
* `-o`: The processed output, formatted as a feature-by-cell matrix.

Visit the [CLI parameters documentation](https://github.com/BimberLab/nimble/wiki/CLI-Parameters) for more detail about each command, and the [output file format](https://github.com/BimberLab/nimble/wiki/Output-File-Format) documentation for information about how to configure alignment behavior. See the separate R package [nimbler](https://github.com/BimberLab/nimbleR) for integrating nimble data into Seurat objects.
