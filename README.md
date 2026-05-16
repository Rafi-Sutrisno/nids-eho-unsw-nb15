# eho-feature-selection-nids

Multiclass Network Intrusion Detection System (NIDS) using metaheuristic feature selection algorithms (PSO, GA, CSA, HHO, EHO) combined with classical machine learning models on the UNSW-NB15 dataset.

This project is based on and references the paper:

> Yu, H., Zhang, W., Kang, C., & Xue, Y. (2025). **A feature selection algorithm for intrusion detection system based on the enhanced heuristic optimizer.** _Expert Systems With Applications_, 265, 125860. https://doi.org/10.1016/j.eswa.2024.125860

---

## Overview

The goal is to classify network traffic into 10 categories (Normal + 9 attack types) while reducing the number of features used. Five feature selection algorithms are compared against a baseline (all features), and six ML models are evaluated across all combinations — resulting in **30 experimental runs**.

| Item                         | Details                                                         |
| ---------------------------- | --------------------------------------------------------------- |
| Dataset                      | UNSW-NB15                                                       |
| Task                         | Multiclass classification (10 classes)                          |
| Target column                | `attack_cat`                                                    |
| Features after preprocessing | 42                                                              |
| Feature selection methods    | Baseline, PSO, GA, CSA, HHO, EHO                                |
| ML models                    | Decision Tree, Random Forest, Logistic Regression, XGBoost, KNN |

---

## Dataset

**Download here:** [https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)

Place the following files inside a `./data/` folder:

```
data/
├── UNSW_NB15_training-set.csv    (175,341 rows)
└── UNSW_NB15_testing-set.csv     (82,332 rows)
```

### Class Distribution (Training Set)

| Class          | Count  |
| -------------- | ------ |
| Normal         | 56,000 |
| Generic        | 40,000 |
| Exploits       | 33,393 |
| Fuzzers        | 18,184 |
| DoS            | 12,264 |
| Reconnaissance | 10,491 |
| Analysis       | 2,000  |
| Backdoor       | 1,746  |
| Shellcode      | 1,133  |
| Worms          | 130    |

---

## Repository Structure

```
eho-feature-selection-nids/
│
├── data/
│   ├── UNSW_NB15_training-set.csv
│   └── UNSW_NB15_testing-set.csv
│
├── processed_mc/
│   ├── fs_summary.json
│   ├── class_mapping.json
│   ├── mask_pso.npy
│   ├── mask_ga.npy
│   ├── mask_csa.npy
│   ├── mask_hho.npy
│   └── mask_eho.npy
│
├── outputs_mc/                        ← plots & results (auto-generated)
│
├── mc_ml_s1_preprocessing.ipynb
├── mc_ml_s2_fitness.ipynb
├── mc_ml_s3_feature_selection.ipynb
├── mc_ml_s4_models.ipynb
└── mc_ml_s56_train_eval.ipynb
```

---

## Pipeline

```
Section 1 — Preprocessing
  Load CSV → clean null & duplicates → label encode categoricals
  → Min-Max normalize [0,1] → encode attack_cat target → save to processed_mc/

Section 2 — Fitness Function
  Define evaluator: CART Decision Tree + 5-fold CV
  Fitness = 0.99 × (1/Acc) + 0.01 × (SF/NF)

Section 3 — Feature Selection
  Run PSO, GA, CSA, HHO, EHO → save binary feature masks

Section 4 — Model Configuration
  Define hyperparameters for all 5 ML models

Section 5 & 6 — Training, Evaluation & Visualization
  Train each model × each feature mask → metrics + plots
```

---

## Requirements

```bash
pip install scikit-learn pandas numpy matplotlib seaborn xgboost jupyter
```

Python **3.8+**

---

## How to Run

Run the notebooks **in order**:

```
1. mc_ml_s1_preprocessing.ipynb
2. mc_ml_s2_fitness.ipynb
3. mc_ml_s3_feature_selection.ipynb
4. mc_ml_s4_models.ipynb
5. mc_ml_s56_train_eval.ipynb
```

**Quick test mode** — in `mc_ml_s3_feature_selection.ipynb`, the default is set to:

```python
N_ITER_RUN = 50   # change to 500 for full run
N_POP_RUN  = 60
```

Use `N_ITER_RUN = 50` first to verify everything works, then change to `500` for the actual experiment.

**Skip SVM** — in `mc_ml_s56_train_eval.ipynb`:

```python
RUN_SVM = False   # set True to include SVM (much slower)
```

---

## Output Files

All outputs are saved to `./outputs_mc/`:

| File                           | Description                                     |
| ------------------------------ | ----------------------------------------------- |
| `class_distribution.png`       | Class balance visualization                     |
| `heatmap_model_fs.png`         | Accuracy heatmap (model × FS method)            |
| `bar_all_combinations.png`     | Grouped bar chart all combinations              |
| `bar_baseline_vs_eho.png`      | Baseline vs EHO per model                       |
| `confusion_matrix_best.png`    | Normalized confusion matrix of best combination |
| `f1_per_class_best_per_fs.png` | Per-class F1 for each FS method                 |
| `convergence.png`              | Fitness convergence curves                      |
| `all_results.csv`              | Full results table (30 rows)                    |
| `pivot_accuracy.csv`           | Accuracy pivot table                            |

---

## Suggestions

A few things worth trying to extend this project:

- **Handle class imbalance** — minority classes like `Worms` (130 samples) will likely have poor F1. Try `class_weight='balanced'` in sklearn models or SMOTE oversampling before training.
- **Try N_ITER = 500** for feature selection to get more stable and optimal feature subsets, since N_ITER=50 is just for quick testing.
- **Add GRU / LSTM** on top of the selected features to compare deep learning vs classical ML on the same feature subsets.
- **Per-class analysis** — focus on how well rare attack classes (Worms, Shellcode) are detected across different FS methods, since overall accuracy can be misleading on imbalanced data.
- **Statistical significance test** — run each algorithm multiple times with different seeds and use Wilcoxon signed-rank test to confirm EHO's advantage is statistically significant, not just by chance.
- **Try other datasets** — NSL-KDD or CIC-IDS2018 (also used in the original paper) to test generalizability.

---

## Reference

> Yu, H., Zhang, W., Kang, C., & Xue, Y. (2025). A feature selection algorithm for intrusion detection system based on the enhanced heuristic optimizer. _Expert Systems With Applications_, 265, 125860. https://doi.org/10.1016/j.eswa.2024.125860
