# Virus Genome Project

A hands-on learning project: reading a real virus genome with code.

## Why this project?

Vaccine design, diagnostic test design and gene editing all start the same way:

1. **Fetch** a sequence from a public database.
2. **Read** its annotation (where the genes are and what they do).
3. **Translate** genes into proteins.

Doing these steps in code on a real genome teaches the file formats and sanity checks that daily bioinformatics work depends on. This repository is my workspace for learning them.

## What I will build

A Jupyter notebook that:

| Step | What it does | What it teaches |
|------|--------------|-----------------|
| 1. Download the genome | Fetches the reference genome (e.g. SARS-CoV-2, NCBI accession `NC_045512.2`) from NCBI | Public databases, accession numbers, FASTA and GenBank formats |
| 2. Basic statistics | Reports genome length and GC content (the share of the letters G and C) | Sequence objects, simple sanity checks |
| 3. GC content plot | Plots GC content in a sliding window along the genome | Windowed analysis, plotting with matplotlib |
| 4. Find open reading frames (ORFs) | Finds stretches from a start codon (`ATG`) to a stop codon (`TAA`, `TAG`, `TGA`) that could code for protein, in all reading frames | Codons, reading frames, the genetic code |
| 5. Compare with official genes | Checks the predicted ORFs against the annotated gene list in the GenBank record | Reading annotations, judging how accurate a prediction is |
| 6. Translate the spike gene | Extracts the spike (S) gene and translates it into its protein sequence | Translation, checking results against the reference protein |

## Key concepts

- **Genome**: the full genetic sequence of an organism, written as the letters A, C, G and T.
- **GC content**: the percentage of G and C bases; it varies between organisms and between regions of a genome.
- **Codon**: a group of three bases that codes for one amino acid (or a stop signal).
- **Open reading frame (ORF)**: a stretch of sequence from a start codon to a stop codon that could code for a protein.
- **Annotation**: the official record of where genes and other features sit in a genome.
- **Spike protein**: the surface protein coronaviruses use to enter cells; it is the main target of COVID-19 vaccines.

## Tools

- Python 3
- [Jupyter Notebook](https://jupyter.org/)
- [Biopython](https://biopython.org/) for fetching, parsing and translating sequences
- [matplotlib](https://matplotlib.org/) for plots
- [pandas](https://pandas.pydata.org/) for tables (optional)

## Getting started

```bash
pip install biopython matplotlib pandas jupyter
jupyter notebook
```

NCBI asks programs that use its Entrez service to give an email address. Set your own in the notebook:

```python
from Bio import Entrez
Entrez.email = "your.email@example.com"
```

## Project status

- [ ] Download the genome
- [ ] Report length and GC content
- [ ] Plot GC content along the genome
- [ ] Find open reading frames
- [ ] Compare ORFs with the official gene list
- [ ] Translate the spike gene

## Learning goals

By the end of this project I should be able to:

- fetch sequences and records from NCBI programmatically
- read and work with FASTA and GenBank files
- compute basic sequence statistics and plot them
- explain and find open reading frames
- check my own results against official annotations
- translate a gene into its protein
