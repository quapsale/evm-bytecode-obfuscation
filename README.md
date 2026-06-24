# EVM Bytecode Obfuscation

[![Paper DOI](https://img.shields.io/badge/IEEE_Access_2026-10.1109%2FACCESS.2026.3662238-blue.svg)](https://doi.org/10.1109/ACCESS.2026.3662238)
[![Dataset DOI](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.15660760-purple.svg)](https://doi.org/10.5281/zenodo.15660760)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Overview
This repository contains the core software utilities, analytical scripts, and execution frameworks for extracting features from Ethereum smart contract bytecode to evaluate obfuscation techniques and detect hidden malicious logic. 

This project serves as the official implementation for the peer-reviewed paper: *"Seeing Through EVM Bytecode Obfuscation"* (IEEE Access 2026).

---

## 🗄️ Architecture & Data Availability Split

To maintain optimal execution efficiency, this project partitions lightweight codebase elements from structural, multi-gigabyte evaluation assets.

### 📦 1. Codebase Archive (Local GitHub Entry)
The core analytical utilities, scripts, configuration formats, and processed CSV frameworks are encapsulated directly inside the repository in a compressed archive (**`evm_obfuscation.tar.xz`**, ~53.2 MB).

### 🛢️ 2. Deep Modeling Assets & Datasets (Zenodo Hosting)
Due to size barriers, the complete evaluation environment, large-scale graph layouts, and trained model weights (**~5.4 GB compressed**) are permanently preserved on Zenodo.
👉 **[Download the Heavy Artifacts Pack on Zenodo](https://doi.org/10.5281/zenodo.15660760)**

The Zenodo distribution archive provides:
* 📁 **`data/`**: Large-scale complete raw bytecodes and processed experimental training datasets.
* 📁 **`cfg/`**: Compiled structural control flow graph (CFG) representations and cached graph edit distance matrices.
* 📁 **`gas/`**: Full profiling datasets and benchmarks quantifying the operational gas overhead metrics introduced across obfuscation variants.
* 📁 **`ml/`**: Heavy pre-trained machine learning model checkpoints, weights matrices, and neural configuration weights.
* 📁 **`hevm/`**: Full semantic equivalence resolution evaluations and verification outputs generated via `hevm`.

---

## 🚀 Environment Setup & Installation

### Prerequisites
* **Operating System:** UNIX-like environments (Linux, macOS)
* **Python Runtime:** v3.10.12

### Execution Steps
```bash
# 1. Clone the core repository
git clone git@github.com:quapsale/evm-bytecode-obfuscation.git
cd evm-bytecode-obfuscation

# 2. Extract the local code layout archive
tar -xvf evm_obfuscation.tar.xz

# 3. Initialize and activate a clean Python virtual environment
python3 -m venv venv
source venv/bin/activate

# 4. Install framework dependencies via pip
pip install -r requirements.txt
```

---

## 👥 Authors
* **Pasquale De Rosa** – *University of Neuchâtel* – [pasquale.derosa@unine.ch](mailto:pasquale.derosa@unine.ch)
* **Pascal Felber** – *University of Neuchâtel* – [pascal.felber@unine.ch](mailto:pascal.felber@unine.ch)
* **Valerio Schiavoni** – *University of Neuchâtel* – [valerio.schiavoni@unine.ch](mailto:valerio.schiavoni@unine.ch)

---

## 📄 Citation
If you employ this toolchain framework, implement the analytical scripts, or rely on the Zenodo data benchmarks within a scientific evaluation, please cite our IEEE Access publication:

```bibtex
@article{derosa2026seeing,
  author    = {De Rosa, Pasquale and Felber, Pascal and Schiavoni, Valerio},
  journal   = {IEEE Access}, 
  title     = {Seeing Through EVM Bytecode Obfuscation}, 
  year      = {2026},
  volume    = {14},
  pages     = {25515-25536},
  doi       = {10.1109/ACCESS.2026.3662238}
}
```
