# Automated Genomic K-Mer Frequency Feature Extractor

## 🧬 Project Overview
This repository contains an advanced bio-data engineering pipeline written in Python that tokenizes continuous genomic sequences into standardized numerical vector spaces. By extracting overlapping nucleotide sequences of custom length $K$ (K-mers), the application converts abstract raw sequence data into algorithmic feature profiles suitable for downstream Machine Learning models.

## 🔬 Biological & AI Relevance
Standard Deep Learning models and numeric classifiers cannot interpret raw character strings directly. Converting genomes into K-mer frequency profiles is an absolute prerequisite for:
* **Natural Language Processing (NLP) for Genomes**: Treating K-mers as molecular "words" to train advanced Transformer or CNN models.
* **Alignment-Free Phylogenetics**: Computing evolutionary distances between completely distinct viral strains without resource-intensive sequence alignments.
* **Pathogen Vectorization**: Compiling discrete biometric patterns to automatically differentiate viral families (e.g., Flaviviruses like Zika vs. Coronaviruses).

## 🛠️ Tech Stack & Skills Demonstrated
* **Bioinformatics**: Biopython (`Bio.Entrez` remote genome streaming & `Bio.SeqIO` fasta dictionary handling)
* **Data Processing**: Pandas vector matrix conversions, custom dictionary algorithmic counters
* **Visualization**: Matplotlib, Seaborn comparative feature scaling plots
* **Domain Focus**: Biological Feature Engineering / Natural Language Processing for Genomics / Vector Space Processing

---
## 🚀 Try It Yourself (Interactive Run)
You can run and test this genomic tokenization and feature extraction pipeline directly in your browser without installing anything. Click the button below to launch the live environment:

[![Open In Colab](https://shields.io)](https://colab.research.google.com/drive/11jtui6MwPsocWblLi3r3g-7C4e2hsAWG?usp=sharing)
