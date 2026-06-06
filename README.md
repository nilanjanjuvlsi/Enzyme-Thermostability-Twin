# Enzyme Thermostability Digital Twin

A lightweight machine learning pipeline that predicts enzyme melting temperature (Tₘ) and identifies stabilizing single-point mutations directly from amino acid sequences. 

This tool utilizes representations from the ESM-2 protein language model (650M parameters) combined with a gradient-boosted decision tree (XGBoost) to bypass expensive 3D structural modeling and molecular dynamics simulations. It was successfully validated via in silico deep mutational scanning of the plastic-degrading enzyme *Ideonella sakaiensis* PETase (IsPETase).

## Key Features
* **Sequence-to-Stability:** Predicts absolute melting temperatures (°C) from 1D amino acid strings.
* **Leakage-Free Training:** Built on the Meltome Atlas dataset with strict 90% homology reduction via CD-HIT.
* **Lightweight Inference:** Runs efficiently on standard cloud hardware (e.g., Google Colab T4 GPU) or local workstations with 16GB RAM.
* **Virtual Screening:** Includes an automated deep mutational scanning (DMS) module to test all possible single-point mutations for a target enzyme.

## Hardware Requirements
* **GPU:** 16GB VRAM recommended for fast ESM-2 inference (NVIDIA T4, RTX 3050, or better).
* **RAM:** 16GB system memory.
* **Storage:** 10GB free space for the ESM-2 model weights and numpy embedding arrays.

## Repository Structure
```text
Enzyme-Thermostability-Twin/
├── README.md
├── environment.yml                  # Conda environment configuration
├── notebooks/
│   └── Enzyme_Digital_Twin.ipynb    # Full pipeline in a Jupyter Notebook
├── src/
│   ├── 01_data_curation.py          # Length filtering and CD-HIT homology reduction
│   ├── 02_extract_features.py       # ESM-2 embedding generation with FP16 precision
│   ├── 03_train_model.py            # XGBoost regressor training and evaluation
│   └── 04_run_dms.py                # Deep mutational scanning inference pipeline
├── models/
│   └── optimized_thermostability_twin.json # Pre-trained XGBoost weights
└── data/
    └── ispetase_mutation_scan.csv   # Resulting DMS data for IsPETase
