# 📊 Credit Scoring Modeling Project – README

## Overview
This project builds an **end-to-end credit scoring pipeline** to estimate **probability of default (PD)** using structured applicant data.  
The workflow follows **banking and regulatory best practices**, with strict separation between raw data, EDA, feature engineering, modeling, and evaluation.

---

## Project Flow
1. **Data Ingestion & EDA**
   - Load raw data and perform structural sanity checks
   - Analyze distributions using adaptive binning (Freedman–Diaconis)
   - Study class imbalance and feature behavior
   - Inspect correlations and pairwise default separation

2. **Feature Engineering**
   - Winsorization (5–95%) to control outliers
   - Log and z-score transformations for stability
   - Construction of **Total Credit Debt**
   - Affordability modeling:
     - Monthly income
     - Payment capacity (45% rule)
     - Debt closure time (economic interpretation)
   - Occupation/income-proxy dummy variables

3. **Train/Test Strategy**
   - Single **stratified 80/20 split**
   - Saved datasets for reproducibility and auditability
   - Strict leakage prevention

4. **Modeling**
   - Logistic Regression (interpretable PD baseline)
   - Random Forest (nonlinear benchmark)
   - XGBoost (high-capacity model with imbalance handling)

5. **Evaluation**
   - ROC-AUC, PR-AUC, KS (train vs test)
   - Confusion matrix diagnostics
   - Overfitting detection and model stability comparison

---

## Key Findings
- Dataset is **highly imbalanced** → accuracy is not informative
- Logistic regression shows **stable out-of-sample performance**
- Tree-based models overfit without careful regularization
- Default 0.5 probability threshold is **not suitable** for credit risk

---

## Outputs
- `credit_scoring_model_data.csv` – model-ready dataset
- `credit_scoring_train_80.csv` / `credit_scoring_test_20.csv` – fixed splits
- Performance comparison tables across models
- Diagnostic plots (distributions, scatter, correlations)

---

## Next Steps
- Probability calibration (Platt / Isotonic)
- Optimal cutoff selection (KS or cost-based)
- Stability metrics (PSI / CSI)
- Transition toward scorecard or production PD model

---

## Purpose
This repository is designed for:
- Academic research
- Credit risk modeling practice
- PD scorecard development
- Regulatory-aligned analytics (IFRS / ICAAP context)

**Focus:** interpretability, robustness, and economic logic over raw accuracy.
