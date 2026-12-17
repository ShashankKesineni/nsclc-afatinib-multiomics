# Multi-Omics Integration for Afatinib Drug-Response Prediction in NSCLC

Analysis code accompanying the manuscript *"Beyond Single-Omics: Evaluating Multi-Omics Integration for Drug-Response Prediction in Non-Small Cell Lung Cancer."*

## Overview

This repository contains the complete reproducible Jupyter notebook used to evaluate whether early-fusion multi-omics integration (gene expression, somatic mutations, and copy-number variation) improves Afatinib sensitivity (`LN_IC50`) prediction over single-omics models and a mean-prediction baseline across **84 matched non-small cell lung cancer (NSCLC) cell lines**.

Key analyses implemented in `Afatinib_NSCLC_Final_Analysis.ipynb`:
- **Leakage-free repeated nested cross-validation:** 5 outer folds × 5 random seeds (`21, 42, 55, 73, 100`) with 3-fold inner cross-validation (`GridSearchCV` optimizing negative MAE) for `SimpleImputer(strategy="median") → SelectKBest(f_regression) → StandardScaler → Ridge`.
- **Model comparison:** Mean-prediction baseline, gene expression (`40,897` features), somatic mutations (`19,468` binary features), CNV (`18,003` features), and early-fusion multi-omics (`78,368` features), evaluated by MAE, RMSE, and $R^2$.
- **Secondary analyses:** Prediction-error and compression analysis, feature-selection stability across 100 outer-fold refits, 100-iteration shuffled-response permutation test for the mutation-only model, EGFR driver-variant vs. coding-variant Mann–Whitney U analysis, and an exploratory 6-feature EGFR-focused Ridge model.
- **Figure generation:** Reproduces Figures 1–5 from the manuscript.

## Repository Structure

```text
.
├── Afatinib_NSCLC_Final_Analysis.ipynb   # Main analysis and figure-generation notebook
├── requirements.txt                      # Python package versions used in the study
├── .gitignore                            # Excludes raw/processed data and local checkpoints
└── README.md
```

## Data Sources

Raw datasets are publicly available and are not redistributed in this repository:
1. **Molecular profiles (gene expression, somatic mutations, CNV):** [Cell Model Passports](https://cellmodelpassports.sanger.ac.uk/) (van der Meer et al., *Nucleic Acids Research*, 2019).
2. **Afatinib drug-response (`LN_IC50`):** [Genomics of Drug Sensitivity in Cancer (GDSC2)](https://www.cancerrxgene.org/) / Wellcome Sanger Institute dataset documentation (`https://depmap.sanger.ac.uk/documentation/datasets/drug-sensitivity/`).

To run the notebook end-to-end, place the aligned input tables in the following relative directory structure (or set the `PROJECT_DIR` environment variable):

```text
data_processed/aligned_afatinib/
├── expression.csv
├── mutations.csv
├── cnv.csv
└── afatinib_ln_ic50.csv

data_raw/
├── nsclc_mutations.csv
└── nsclc_tpm_clean.csv
```

## Environment & Reproduction

Tested with **Python 3.13.18** on Linux (`x86_64`).

```bash
# 1. Clone the repository
git clone https://github.com/ShashankKesineni/nsclc-afatinib-multiomics.git
cd nsclc-afatinib-multiomics

# 2. Create a virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scriptsctivate
pip install -r requirements.txt

# 3. Launch Jupyter and run the notebook
jupyter notebook Afatinib_NSCLC_Final_Analysis.ipynb
```

Outputs and figures are written to `./final_analysis_outputs/` by default. If running in Google Colab with data stored in Google Drive, uncomment the `drive.mount` lines in Cell 1 and set `PROJECT_DIR` to your Drive folder.
