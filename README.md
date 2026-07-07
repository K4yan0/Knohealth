# Mechanism-Aware AMR Prediction (`Knohealth`)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-2.4.0-orange.svg)](https://pytorch-geometric.readthedocs.io/)

An open-source geometric deep learning platform designed to decouple biological resistance mechanisms from evolutionary lineage confounding in bacterial genomics.

---

## The Scientific Problem: Lineage Confounding

While modern deep learning architectures can predict Antimicrobial Resistance (AMR) phenotypes from raw nucleotide sequences with high accuracy (>90% AUROC), they often act as statistical shortcuts. Because bacteria reproduce clonally, standard sequence-based models often memorize population-specific background mutations (lineage markers) rather than isolating true causal biological determinants. Consequently, these models collapse when evaluating unobserved, phylogenetically distinct bacterial populations.

`Knohealth` solves this by introducing functional Pan-Genome Graph Neural Networks (GNNs) evaluated on rigorous, lineage-aware phylogenetic splits.

---

## Architectural Overview

This framework benchmarks and provides two distinct paradigms of genome representation:

1. **Sequence Baseline Model:** A k-mer/Tokenized 1D-CNN and LightGBM model acting as a control to demonstrate lineage bias.
2. **Pan-Genome GNN (Proposed):** An attention-based Graph Neural Network processing graph structures where nodes represent distinct alleles/genes and edges map structural genomic contiguity or protein-protein interactions.

### Intrinsic XAI Formulation
To enforce biological validity, the graph attention weights are regularized to guarantee explanation sparsity, guiding the network to extract isolated locus biomarkers:

$$\min_{\theta} \mathcal{L}_{\text{classification}}(y, \hat{y}) + \lambda \|\mathbf{M}\|_1$$

Where $\mathbf{M}$ is the learned edge/node attention mask verified programmatically against the Comprehensive Antibiotic Resistance Database (CARD).

---

## Repository Structure

```text
├── .github/             # CI/CD Workflows, issue templates, and PR templates
├── data/                # Data downloaders, parsing scripts for BV-BRC and CARD
├── pipelines/           # Nextflow workflows for genome assembly and graph construction
├── src/                 # Core library code
│   ├── baselines/       # Tokenized sequence and tabular k-mer models
│   ├── models/          # PyTorch Geometric GNN architectures
│   ├── explain/         # Interpretability engines (GNNExplainer, Custom Attention Maps)
│   └── utils/           # Evaluation metrics (Phylogenetic splitters, IoU calculations)
├── notebooks/           # Exploratory data analysis and figure generation
├── tests/               # PyTest unit tests for core layers and data loaders
└── requirements.txt     # Python dependencies
```

---

## Quick Start & Installation

Prerequisites

Ensure you have mamba or conda installed alongside system-level bioinformatics tools (prokka, roary).

```bash
# Clone the repository
git clone [https://github.com/yourusername/amr-explain.git](https://github.com/yourusername/amr-explain.git)
cd amr-explain

# Create environment and install dependencies
conda env create -f environment.yml
conda activate amr-explain
```

---

## Development Roadmap

[ ] Phase 1: Multi-species data ingestion pipelines (BV-BRC) and phylogenetic block split generation.

[ ] Phase 2: Baseline k-mer models training and benchmark replication under lineage pressure.

[ ] Phase 3: Pan-genome graph construction and PyTorch Geometric training loops.

[ ] Phase 4: Implementation of automated CARD-matching explainability score (Intersection over Union).

---

## Contributing & Collaboration

This is an active research project. We welcome collaboration from machine learning researchers and clinical microbiologists alike. If you wish to contribute an evaluation metric or test on a private clinical cohort, please open an Issue to discuss the experimental design.

