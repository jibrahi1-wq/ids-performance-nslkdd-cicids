# Group 4 – Network Intrusion Detection System (IDS) Project

## Overview
Multi-class network intrusion detection on NSL-KDD and CICIDS2017 datasets.
Models: Decision Tree (baseline), Random Forest, XGBoost, MLP Neural Network.

## Setup Instructions

### 1. Clone / Download
Place all notebook files and CSV data in the same working directory.

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Data
- **NSL-KDD**: Auto-downloaded from GitHub (KDDTrain+.txt, KDDTest+.txt) in Cell 2.
- **CICIDS2017**: Place the 8 CSV files in your Colab working directory (or Google Drive path configured in Cell 0).

### 4. Run
Run all cells sequentially in `Update3.ipynb`.
Expected total runtime: **~20–30 minutes** on Google Colab (CPU).

## Preprocessing Pipeline
1. Load raw CSV / TXT files.
2. Drop NaN/Inf values.
3. LabelEncoder on categorical features and target labels.
4. Stratified 80/20 train/test split (`random_state=42`).
5. StandardScaler fitted on training set only, applied to test set.

## Reproducibility
- Global random seed: `RANDOM_SEED = 42` applied to all models and `np.random.seed(42)`.
- All models initialized with `random_state=42`.

## Output Files
- `confusion_matrix_*.png` – Confusion matrices for all models
- `model_comparison_table.csv` – Baseline vs. extended model metrics
- `feature_importance_nslkdd.png` – Feature importance plot
- `feature_reduction_nslkdd.png` – Feature reduction experiment
- `per_attack_type_f1.png` – Per-attack-family F1 analysis
- `realtime_latency_nslkdd.png` – Latency simulation results
- `requirements.txt` – Python dependencies
