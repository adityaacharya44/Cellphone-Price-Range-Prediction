# Cell Phone Price Range Prediction

A multiclass machine-learning project that predicts a mobile phone's **price range** from its hardware and connectivity specifications.

## Project objective

Predict the `price_range` class from mobile specifications such as battery capacity, RAM, internal memory, processor cores, screen dimensions, camera specifications, and connectivity features.

The target labels in the supplied project brief are:

| Label | Meaning |
|---:|---|
| 0 | Low cost |
| 1 | Medium cost |
| 2 | High cost |
| 3 | Very high cost |

This is a **classification** task, not an exact-price regression task.

## Repository structure

```text
.
├── data/
│   └── datasets_11167_15520_train.csv
├── notebooks/
│   └── Cellphone_Price_Range_ML_Project.ipynb
├── .gitignore
├── .gitattributes
├── requirements.txt
└── README.md
```

## Notebook workflow

The notebook is organized as an end-to-end workflow:

1. Load the dataset and inspect its shape, columns, types, missing values, duplicates, and summary statistics.
2. Clean and validate the data.
3. Perform EDA:
   - Target class distribution
   - Feature distributions
   - Boxplots and IQR-based outlier inspection
   - Feature relationships by price class
   - Correlation heatmap and strongest correlated feature pairs
   - Pairwise plots for highly price-associated features
4. Create a stratified train/test split.
5. Train and compare five classifiers:
   - Logistic Regression
   - K-Nearest Neighbors
   - Support Vector Machine (RBF)
   - Random Forest
   - Extra Trees
6. Tune hyperparameters with stratified cross-validation.
7. Compare baseline and tuned model metrics.
8. Select a model using cross-validation weighted F1.
9. Evaluate the selected model on the held-out test set.
10. Review confusion matrix, classification report, permutation feature importance, and business implications.

The test split is held out from model fitting and hyperparameter search. Run the notebook from top to bottom to generate the actual metrics and charts for your environment.

## Dataset

The notebook expects the CSV at:

```text
data/datasets_11167_15520_train.csv
```

If you move the CSV, update `DATA_PATH` in the notebook accordingly.

The dataset contains labeled examples and the `price_range` target. The provided file is a training dataset; the notebook creates a stratified holdout from it to estimate performance on unseen rows. This is not a separate external production dataset.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Start Jupyter

```bash
jupyter notebook
```

Open `notebooks/Cellphone_Price_Range_ML_Project.ipynb` and select **Run All**.

## Evaluation metrics

The notebook reports:

- Accuracy
- Weighted precision
- Weighted recall
- Weighted F1-score
- Weighted one-vs-rest ROC-AUC (where probability estimates are available)
- Confusion matrix
- Per-class precision, recall, and F1-score

Weighted metrics account for each class's support. The confusion matrix and per-class report should also be reviewed; accuracy alone can hide class-specific weaknesses.

## Reproducibility

- A fixed random seed is used for train/test splitting and cross-validation.
- Preprocessing is performed inside scikit-learn pipelines to reduce data leakage.
- Hyperparameter selection uses training data only.
- Final test metrics are calculated after model selection.

Exact results can vary with library versions or changes to the dataset. The notebook's executed output is the source of truth for the results from a particular run.

## Business use and limitations

Feature importance can help identify which phone specifications are most influential in the trained model's predictions. These findings can inform product-segment planning and comparisons between proposed phone configurations.

The model predicts a **price category**, not a recommended selling price, profit, or market demand. Before production use, validate it on recent independently collected market data, monitor class-wise performance and data drift, and review errors with product/pricing stakeholders.

## Notes for publishing to GitHub

- Review the dataset's source and redistribution terms before committing it to a public repository. If redistribution is not permitted, remove the CSV from the repository and document how to obtain it.
- Do not commit virtual environments, credentials, local configuration, or large generated artifacts.
- Add a license only after deciding which license you want to apply to your code and confirming you have rights to license all included material.
