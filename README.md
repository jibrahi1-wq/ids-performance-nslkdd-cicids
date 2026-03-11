# Network IDS Performance: Attack-Specific vs General-Purpose Classifiers

## Project Overview
This project evaluates attack-specific specialized models versus general-purpose classifiers for Network Intrusion Detection Systems (IDS) using NSL-KDD and CICIDS2017 datasets.

## Research Questions
1. Which ML models (Decision Trees, Random Forests) perform best for different attack types?
2. Do specialized models outperform general models in real-time SOC environments?
3. How does class imbalance impact detection, and can `class_weight='balanced'` improve rare attack detection?

## Setup
```bash
pip install -r requirements.txt
```

## Datasets
See `data/README.md` for download instructions.

## How to Reproduce
1. Download datasets (see `data/README.md`)
2. Upload CICIDS2017 files to Google Drive
3. Open and run `notebooks/Update3_FIXED.ipynb` in Google Colab
4. Results will be saved to Colab workspace

## Results
- **Confusion Matrices**: `results/figures/`
- **Performance Metrics**: `results/tables/`
- **Final Report**: `paper/final_report.pdf`

## Key Findings
- Decision Trees achieved 97.5% accuracy but failed on rare attacks (Heartbleed, Infiltration)
- Random Forest improved minority class detection
- `class_weight='balanced'` intervention increased Macro F1 for rare attacks
- Computational cost analysis shows trade-offs between training time and inference speed

## Authors
Jamal Ibrahim, Yafet Hagege, Bora Shin, Noah Fein
BUDT 757 - IDS Performance Project
