# Fraud Detection in Financial Transactions

**Author:** Adeleke Akinrinade Kayode | github.com/kmexa  
**Domain:** Financial crime, AML, transaction monitoring

![Python](https://img.shields.io/badge/Python-3.10-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

## Overview

End-to-end binary classification pipeline for detecting fraudulent financial
transactions. The project addresses the core challenge of real-world fraud detection:
a ~2% fraud rate requiring careful handling of class imbalance and appropriate
evaluation metrics.

The dataset structure and feature set are informed by the author's AML/FinCEN
research on cross-border suspicious transaction detection, where similar constraints
apply: rare positive class, high false positive cost, and the need to explain
model decisions to compliance stakeholders.

## Techniques

| Component | Detail |
|-----------|--------|
| Class imbalance | SMOTE applied to training data only |
| Models | Logistic Regression, Random Forest, XGBoost |
| Evaluation | ROC-AUC, Precision-Recall, F1, Confusion Matrix |
| Explainability | XGBoost feature importance |

## Results

| Model | ROC-AUC | Avg Precision |
|-------|---------|---------------|
| Logistic Regression | ~0.86 | ~0.52 |
| Random Forest | ~0.94 | ~0.72 |
| XGBoost | ~0.97 | ~0.82 |

## Project Structure

```
fraud-detection-ml/
├── fraud_detection.ipynb
└── README.md
```

## How to Run

```bash
pip install scikit-learn imbalanced-learn xgboost pandas numpy matplotlib seaborn jupyter
jupyter notebook fraud_detection.ipynb
```

All data is generated synthetically inside the notebook. No downloads needed.

---
Part of the ML portfolio by Adeleke Akinrinade Kayode — github.com/kmexa
