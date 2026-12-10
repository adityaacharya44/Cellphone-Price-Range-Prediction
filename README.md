# Cell Phone Price Range Prediction

## About the Project

I built this project to predict the price category of a mobile phone using its technical specifications. The goal is to understand how features such as RAM, battery power, internal memory, camera quality, and connectivity relate to the phone's price range.

This is a **multiclass classification** problem. The model predicts one of four categories rather than an exact selling price.

| Price Range | Category |
|---:|---|
| 0 | Low cost |
| 1 | Medium cost |
| 2 | High cost |
| 3 | Very high cost |

## Dataset

The dataset contains mobile phone specifications and a `price_range` target column.

Some of the features included are:

- Battery power
- Bluetooth and dual SIM availability
- 3G and 4G support
- Clock speed and number of processor cores
- Front and primary camera megapixels
- Internal memory and RAM
- Pixel resolution (height and width)
- Screen dimensions
- Mobile weight
- Talk time
- Touchscreen and Wi-Fi availability

## Exploratory Data Analysis

I explored the dataset to understand its structure, feature distributions, and relationships with the target variable.

The analysis includes:

- Dataset shape, data types, summary statistics, and missing-value checks
- Duplicate-record checks
- Price-range class distribution
- Feature histograms and boxplots
- Outlier inspection using the IQR method
- Feature comparisons across price categories
- Correlation heatmap and highly correlated feature pairs
- Pairwise visualizations of selected features

The correlation and feature-importance analysis helps identify which specifications are most useful for distinguishing between price categories. Correlation indicates association, not causation.

## Machine Learning Models

I compared five classification algorithms:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Random Forest
5. Extra Trees Classifier

The notebook evaluates baseline models and then applies hyperparameter tuning using `GridSearchCV` with stratified cross-validation.

## Model Evaluation

I compare the models using:

- Accuracy
- Weighted precision
- Weighted recall
- Weighted F1-score
- Weighted one-vs-rest ROC-AUC, where available

The selected model is evaluated on a stratified holdout test set that is kept separate from model training and hyperparameter tuning. Its performance is also examined using a classification report and confusion matrix.

## Feature Importance and Business Understanding

Feature importance is used to understand which mobile specifications have the greatest influence on the model's predictions. This can help when comparing phone configurations and understanding which hardware features are associated with different price segments.

The model predicts a price category only. It does not estimate an exact selling price, profit, or customer demand.

## Project Files

- `notebooks/Cellphone_Price_Range_ML_Project.ipynb` — data analysis, visualizations, model training, tuning, comparison, and evaluation.
- `data/datasets_11167_15520_train.csv` — dataset used for the analysis.
- `requirements.txt` — Python libraries used in the notebook.

## Conclusion

This project brings together exploratory data analysis and supervised machine learning to study the relationship between mobile phone specifications and price categories. Comparing multiple algorithms and evaluating the selected model on unseen holdout data provides a basis for understanding how well phone price ranges can be classified from their specifications.
