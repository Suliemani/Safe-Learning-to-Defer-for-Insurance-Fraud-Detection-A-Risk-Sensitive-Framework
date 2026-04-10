# Safe Learning to Defer for Insurance Fraud Detection

This repository implements a **safe learning-to-defer framework** for insurance fraud detection, combining **machine learning, uncertainty estimation, and risk-aware decision making**.

The system improves reliability by **deferring uncertain predictions to human investigators**, reducing costly errors in high-stakes fraud detection scenarios.

---

## Overview

Traditional fraud detection models are forced to make predictions on every claim, even when uncertain. This project introduces a **human-in-the-loop pipeline** where:

1. A model predicts fraud probability  
2. Uncertainty is estimated  
3. High-risk or ambiguous cases are **deferred**  
4. Deferred cases are handled by a human investigator  

The framework integrates:
- Bayesian-style uncertainty analysis  
- Risk-sensitive evaluation (e.g. tail-risk awareness)  
- Strong baseline comparisons  
- Calibration and statistical diagnostics  

---

## Repository Structure

```text
.
├── fraud_model.py                     # Data preprocessing and core pipeline
├── fraud_model_advanced.py            # Bayesian analysis and diagnostics
├── fraud_model_l2d.py                 # Learning-to-defer implementation
├── fraud_model_experiments.py         # Experimental evaluation pipeline
├── fraud_model_new_baselines.py       # Baseline models and comparisons
├── fraud_model_advanced_report.md     # Detailed experiment report
├── run_all_experiments.ipynb          # End-to-end experiment notebook
├── insurance_fraud_claims.csv         # Dataset
├── requirements.txt                  # Dependencies
└── Samuel Zhang | Miltiades Georgantzis | Sulieman Ibsais.pdf  # Paper
