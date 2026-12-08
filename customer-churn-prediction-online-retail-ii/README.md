# Customer Churn Prediction on Online Retail II: Leakage-Safe Temporal Evaluation

Churn prediction on the Online Retail II transaction log, which has no churn label.
Churn is defined at a monthly cutoff as no valid purchase in the next 90 days (365-day observation
window). A valid purchase is an invoice that is not fully reversed by a cancellation, judged with
information available at the evaluation date.

Four tuned models (logistic regression, random forest, XGBoost, LightGBM) are compared with a
recency-only baseline under a chronological split with a 90-day embargo and a single look at the test set.

## Main findings
- The selected random forest reaches a test PR-AUC of about 0.74 (95% CI 0.716-0.756), against 0.679
  for the recency-only score and a test churn prevalence of 0.505.
- The four models are statistically indistinguishable on validation; the gain over recency is about
  +0.03 PR-AUC on validation and +0.06 on test.
- Predicted probabilities are not calibrated across periods (test ECE 0.129), so the score is best
  used as a risk ranking rather than as a probability.

## Repository structure
- notebooks/ : 01 EDA, 02 Data Cleaning, 03 Churn Labeling, 04 Feature Engineering,
  05 Temporal Splitting, 06 Model Training, 07 Model Evaluation, 08 SHAP Explainability,
  09 Robustness Checks
- reports/ : result tables, split and churn configuration, and the pre-registered selection protocol
- models/ : trained models and model_registry.json
- data/ : instructions for the raw data and the processed splits (see data/README.md)

## How to run
The notebooks were run in Google Colab with this layout on Google Drive:
MyDrive/churn_project/{data, reports, models}. Download the raw dataset first (see data/README.md),
then run the notebooks in order. The processed splits, reports and models are included so the numbers
can be checked without re-running the whole pipeline.

## Reproducibility notes
- reports/selection_protocol.json was written, with its SHA-256, before the test set was read.
- The test set is used once for the final evaluation and never for tuning or thresholds.
- Model files (.joblib) are pickled scikit-learn, XGBoost and LightGBM objects. Load them only from
  this repository and with compatible library versions.

## Data and citation
Data: Online Retail II, UCI Machine Learning Repository, CC BY 4.0 (donor: Daqing Chen).
Paper: Rizky, M. A. and Chalidi, M. E., under review.
