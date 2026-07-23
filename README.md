# Quantum-MicroKPNN-MT

A Quantum-Enhanced Microbial Knowledge-Primed Neural Network (MicroKPNN) framework for multi-task microbiome analysis. This project integrates biological prior knowledge with quantum machine learning techniques to improve disease prediction and microbiome-based classification while maintaining model interpretability.

---

## Overview

Quantum-MicroKPNN-MT extends the traditional MicroKPNN architecture by incorporating quantum neural network components into the learning pipeline. The framework leverages microbial taxonomy, metabolite associations, and microbial interaction networks to build biologically meaningful neural architectures while exploring the advantages of quantum-enhanced feature learning.

The model is designed for microbiome-based disease prediction using microbial abundance profiles and supports multi-task learning for improved generalization across multiple disease datasets.

---

## Features

- Quantum-enhanced MicroKPNN architecture
- Multi-task disease classification
- Knowledge-primed neural network design
- Taxonomy-aware neural connections
- Metabolite-species interaction integration
- Community structure-based feature learning
- Five-fold cross-validation
- Model interpretation utilities
- Generalization experiments
- Support for multiple microbiome datasets

---

## Repository Structure

```
Quantum-MicroKPNN-MT/
│
├── Dataset/
│   ├── metadata.csv
│   ├── relative_abundance.csv
│   ├── train_metadata.csv
│   ├── test_metadata.csv
│   └── ...
│
├── Default_Database/
│   ├── names.dmp
│   ├── nodes.dmp
│   ├── metabolite_species_association.txt
│   └── ...
│
├── benchmark/
│   ├── baseline_all_kfold.py
│   ├── baseline_disease_kfold.py
│   └── dataset.py
│
├── lib/
│   ├── model.py
│   ├── dataset.py
│   ├── train_meta.py
│   ├── train_meta_kfold.py
│   ├── explanation_utils.py
│   └── ...
│
├── output/
│   ├── Checkpoint/
│   ├── NetworkInput/
│   └── Record/
│
├── MicroKPNN_MT.py
├── get_taxonomy.py
├── unzip_data.py
├── requirements.yml
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/Sainath-Reddy7/Quantum-MicroKPNN-MT.git
cd Quantum-MicroKPNN-MT
```

### Create the Conda environment

```bash
conda env create -f requirements.yml
```

Activate the environment:

```bash
conda activate <environment_name>
```

---

## Dataset

The framework operates on microbiome relative abundance profiles together with sample metadata.

Required inputs include:

- Relative abundance matrix
- Sample metadata
- Taxonomic hierarchy
- Metabolite-species associations
- Microbial interaction network

Large datasets are compressed and can be extracted using:

```bash
python unzip_data.py
```

---

## Model Pipeline

```
Microbiome Data
        │
        ▼
Preprocessing
        │
        ▼
Knowledge Graph Construction
        │
        ▼
Taxonomy & Metabolite Encoding
        │
        ▼
Quantum-Enhanced MicroKPNN
        │
        ▼
Multi-Task Learning
        │
        ▼
Disease Prediction
        │
        ▼
Model Interpretation
```

---

## Running Experiments

### Five-fold Cross Validation

```bash
bash exp_5fold.sh
```

### Generalization Experiments

```bash
bash exp_generalizability.sh
```

### Interpretation Experiments

```bash
bash exp_interpretation.sh
```

---

## Python Training

Example:

```bash
python MicroKPNN_MT.py
```

or

```bash
python lib/train_meta_kfold.py
```

---

## Outputs

Training generates:

- Model checkpoints
- Prediction records
- Performance metrics
- Network inputs
- Learned representations

Output directories:

```
output/
├── Checkpoint/
├── NetworkInput/
└── Record/
```

---

## Technologies Used

- Python
- PyTorch
- PennyLane / Quantum Machine Learning
- NumPy
- Pandas
- NetworkX
- Scikit-learn
- Matplotlib

---

## Applications

- Disease prediction
- Human microbiome analysis
- Precision medicine
- Biological network learning
- Explainable AI for microbiomics
- Quantum machine learning research

---

## Future Work

- Larger quantum circuits
- Multi-omics integration
- Graph neural network extensions
- Clinical deployment
- Hybrid quantum-classical optimization
- Improved explainability

---





## Acknowledgements

- MicroKPNN framework
- PyTorch
- PennyLane
- Scikit-learn
- Open-source microbiome research community

---
