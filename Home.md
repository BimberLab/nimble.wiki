# Documentation

nimble is a tool that executes lightweight alignments on custom reference libraries in order to generate supplemental count data from RNA-seq or scRNA-seq inputs. It uses a previously-published [pseudoaligner](https://github.com/10XGenomics/rust-pseudoaligner) to rapidly generate accurate calls.

This documentation provides a comprehensive guide to using nimble, including installation, configuration, supported file formats, and usage. Users can find details on CLI parameters, environment variables, and library format specifications to tailor nimble to their specific alignment needs.

## Getting Started
* [Installation](https://github.com/BimberLab/nimble/wiki/Installation) - Using Docker or Python.
* [Quickstart and Usage](https://github.com/BimberLab/nimble/wiki/Quickstart) - How to perform alignments with nimble.
* [HLA Alignment Vignette](https://github.com/BimberLab/nimble/wiki/HLA-Vignette) - A practical example of creating a custom reference library.

## Configuration
* [Environment Variables](https://github.com/BimberLab/nimble/wiki/Environment-Variables)
* [CLI Parameters](https://github.com/BimberLab/nimble/wiki/CLI-Parameters) - nimble provides a variety of command-line arguments to configure alignment behavior.

## File Formats and Additional Configuration
* [Input Formats](https://github.com/BimberLab/nimble/wiki/Input-Formats) - FASTQ or BAM.
* [Library File Format](https://github.com/BimberLab/nimble/wiki/Library-Format-Specification) - The library file contains many additional parameters for controlling alignment behavior.
* [Output Format](https://github.com/BimberLab/nimble/wiki/Output-File-Format)
* [Methods Walkthrough](https://github.com/BimberLab/nimble/wiki/Methods)

## Support
* [Issues](https://github.com/BimberLab/nimble/issues)

## Other Resources
* [nimble-Seurat adapter](https://github.com/bimberlabinternal/Rdiscvr/blob/master/R/NimbleAppend.R) - This RDiscvr package contains routines for appending nimble output from `nimble report` to a Seurat object, likely to be a separate package in the future.
* [Docker Container](https://github.com/BimberLab/nimble/pkgs/container/nimble)
* [Backend Aligner](https://github.com/BimberLab/nimble)