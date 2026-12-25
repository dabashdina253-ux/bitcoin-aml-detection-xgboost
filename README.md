# bitcoin-aml-detection-xgboost
Bitcoin AML detection using XGBoost, Walk-Forward validation, and SHAP on the Elliptic dataset. 


notebook75dea372a1.ipynb


# Bitcoin AML Detection (`bitcoin-aml-detection-xgboost`)

Bitcoin Anti-Money Laundering (AML) transaction classification using **XGBoost**, **Walk-Forward Validation**, and **SHAP** on the **Elliptic Data Set**.

## Methodology
- **Dataset:** Elliptic Data Set (filtered to labeled classes `1` = illicit and `2` = licit; `46,564` transactions across `168` columns: `42,019` licit, `4,545` illicit). Note: raw feature names are anonymized in the dataset.
- **Leakage-Free Feature Selection:** Top-30 features selected by `gain` importance using only historical data (`time_step < 35`).
- **Validation:** Walk-Forward validation across time steps `35–49` (training on all prior steps `< t`, evaluating on `t`).
- **Imbalance & Decision Threshold:** Cost-sensitive XGBoost (`scale_pos_weight=2.0`) with probability threshold `0.3`.
- **Explainability:** SHAP `TreeExplainer` summary plot to inspect feature impact.

## Results (Time Steps 35–49)
- **ROC-AUC:** `0.9752`
- **Recall:** `0.7812`
- **Precision:** `0.8905`
- **Confusion Matrix:**
  - True Negatives: `15,483` | False Positives: `104`
  - False Negatives: `237` | True Positives: `846`

## Repository Structure
- `notebook75dea372a1.ipynb` — End-to-end Kaggle notebook with training metrics and SHAP plot.
- `.gitignore` — Excludes large datasets, environments, and build artifacts.

