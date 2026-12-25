# Phishing URL Detection

A binary classification study that distinguishes phishing from legitimate URLs using URL text and engineered lexical, domain, structural, and entropy features. Logistic Regression and a multilayer perceptron (MLP) are implemented from scratch in NumPy and compared with scikit-learn and XGBoost models, plus a character-level 1D CNN.

## What it covers

- Fetching the PhiUSIIL phishing URL dataset from the UCI repository
- Label normalization, URL cleanup, duplicate removal, and conflicting-label filtering
- Hand-engineered URL features, including length, character ratios, suspicious terms, domain structure, path/query structure, and entropy
- Scratch Logistic Regression and MLP implementations with gradient checks
- A domain-grouped, stratified train/test split to reduce domain leakage
- Five-fold grouped cross-validation and held-out evaluation using F1, ROC AUC, and false-positive rate
- Comparison with SVM, Decision Tree, Random Forest, XGBoost, and a character-level CNN

## Files

- `Phishing_URL_Detection.ipynb` — full analysis, model implementations, training, evaluation, and feature-importance plot

## Run

The notebook is designed for Google Colab. Open it in Colab and run cells from top to bottom. It installs `ucimlrepo`, `tldextract`, and `xgboost`; the runtime also needs NumPy, pandas, scikit-learn, Matplotlib, and TensorFlow for the 1D CNN. A GPU is only needed to accelerate the CNN; the other models use CPU.

The notebook downloads the dataset from the UCI repository, so internet access is required. Set `SAMPLE` to a positive row count for a quick trial; trial measurements are not final results. Set it to `None` for the full dataset run, which may take a while.

## Evaluation and results

URLs are grouped by registered domain so that a domain cannot appear in both train and test partitions. Imputation and scaling are fitted on training data only. Cross-validation selects the model before the held-out test set is evaluated.

No model performance numbers are claimed here. Run the full notebook to generate `phishing_results.json` and the feature-importance plot. Results depend on the dataset version and runtime environment.

## Label convention

The source dataset uses `1` for legitimate and `0` for phishing. The notebook flips this convention so that **1 means phishing** and **0 means legitimate** throughout its modeling and metric calculations.
