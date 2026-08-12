# RNA-seq Differential Expression Pipeline 🧬

A reproducible bulk RNA-seq analysis workflow for identifying differentially expressed genes between tumor and normal samples, built and used in the context of a colorectal cancer (CRC) transcriptomics study.

> **Note:** This repository documents the **analysis pipeline and methodology only**. Study-specific results, gene lists, and figures are withheld pending publication of the associated manuscript.

---

## Overview

This pipeline takes raw paired-end sequencing reads and produces a quality-controlled, aligned, and quantified expression dataset ready for differential expression analysis. It is organized as a linear, reproducible workflow so any RNA-seq dataset with a tumor-vs-normal (or two-group) design can be processed the same way.

---

## Workflow

---

## Steps

**1. Quality control — FastQC**
Assess per-base quality, GC content, adapter contamination, and duplication levels across all raw FASTQ files before processing.

**2. Trimming — Trim Galore**
Remove adapter sequences and low-quality bases, then re-run quality checks to confirm improvement.

**3. Alignment — HISAT2**
Align trimmed reads to a reference genome using a splice-aware aligner suited to spliced transcriptomic reads. Outputs are converted and sorted with SAMtools.

**4. Quantification — featureCounts**
Summarize aligned reads into a gene-level count matrix using a reference annotation (GTF).

**5. Differential expression — DESeq2**
Model raw counts with a negative binomial framework, normalize for library size, and test for differential expression between groups. Results are filtered by adjusted p-value and log2 fold-change thresholds.

---

## Requirements

| Tool | Purpose |
|---|---|
| FastQC | Read quality assessment |
| Trim Galore | Adapter and quality trimming |
| HISAT2 | Splice-aware read alignment |
| SAMtools | SAM/BAM conversion and sorting |
| featureCounts (Subread) | Gene-level quantification |
| R + DESeq2 | Differential expression analysis |

A reference genome (FASTA) and gene annotation (GTF) matching the organism are also required.

---

## Skills demonstrated

- End-to-end bulk RNA-seq processing on a Linux/Ubuntu environment
- Command-line bioinformatics and shell scripting
- Splice-aware alignment and gene-level quantification
- Statistical differential expression analysis in R
- Reproducible, modular pipeline design

## Status

The downstream biological analysis and results from the CRC study associated with this pipeline are part of a manuscript currently in preparation. This repository will be updated with a link to the publication once available.

---

## About

Built by an early-career computational biologist working in cancer transcriptomics and bioinformatics.

