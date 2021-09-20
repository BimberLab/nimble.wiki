# Overview of nimble

nimble is a fast, accurate, and configurable RNA sequence aligner that executes lightweight alignments on arbitrary reference libraries. It uses pseudo-alignment to rapidly generate supplemental calls to complement a data pipeline's primary alignment. It does this with low overhead, making it possible to run supplemental alignments on any machine.

The nimble workflow involves three steps:

1. Generate a nimble library from .fasta or .csv data, which can contain arbitrary metadata for use further down the pipeline
2. Align a nimble library to single or double-paired .fastq data, or a 10x .bam file
3. Filter the alignment output with a suite of post-processing algorithms

## Getting Started
* [Installation](https://github.com/BimberLab/nimble/wiki/Installation)
* [Quickstart and Usage](https://github.com/BimberLab/nimble/wiki/Quickstart)
* [System Requirements](https://github.com/BimberLab/nimble/wiki/System-Requirements)
* [Example Data Analysis](https://github.com/BimberLab/nimble/wiki/Example-Data-Analysis)
* [Libraries](https://github.com/BimberLab/nimble/wiki/Libraries)
* [Issues](https://github.com/BimberLab/nimble/issues)

## Config and Options
* [Environment Variables](https://github.com/BimberLab/nimble/wiki/Environment-Variables)
* [Reporting Methods](https://github.com/BimberLab/nimble/wiki/Reporting-Methods)

## Specifications
* [Input Formats](https://github.com/BimberLab/nimble/wiki/Input-Formats)
* [Library File Format](https://github.com/BimberLab/nimble/wiki/Library-Format-Specification)
* [Debug Output Format](https://github.com/BimberLab/nimble/wiki/Debug-Output-Format)

## Other Links
* [Docker Container](https://github.com/BimberLab/nimble/pkgs/container/nimble)
* [Backend Aligner](https://github.com/BimberLab/nimble)