# Heart Matters: 10-Year CHD Risk Prediction

Predicting 10-year risk of Coronary Heart Disease using the Framingham Heart Study dataset, with a focus on handling missing data and class imbalance properly.

## Problem

Coronary Heart Disease is the leading cause of death globally. Early identification of at-risk individuals can drive lifestyle interventions and preventive care. The Framingham Heart Study is one of the longest-running cardiovascular studies, and its publicly available subset is a strong benchmark for building risk prediction models.

The goal of this project was to build interpretable classification models that predict whether a patient will develop CHD within the next 10 years, while addressing two practical challenges:

- **Missing data** in clinical variables like cholesterol, BMI, and glucose
- **Class imbalance** — only ~15% of patients develop CHD in the 10-year window

## Dataset

- **Source:** Framingham Heart Study (publicly available)
- **Records:** ~4,200 patients
- **Features:** 15 clinical and demographic variables (age, sex, smoking status, blood pressure, cholesterol, BMI, glucose, diabetes status, etc.)
- **Target:** `TenYearCHD` — binary indicator for CHD onset within 10 years

## Approach

### 1. Exploratory data analysis
- Distribution and missingness analysis for each feature
- Correlation analysis between predictors
- Class imbalance check on the target variable (~15% positive class)

### 2. Missing data handling
Used **Multiple Imputation by Chained Equations (MICE)** rather than simple mean/median imputation. MICE preserves the multivariate structure of the data, which matters because variables like glucose, BMI, and cholesterol are correlated and shouldn't be imputed independently.

### 3. Class imbalance
Applied **SMOTE (Synthetic Minority Oversampling Technique)** on the training set only — not the test set — to generate synthetic positive examples without contaminating evaluation.

### 4. Models
- **Logistic Regression** — for interpretability; coefficients map directly to log-odds of CHD risk.
- **Random Forest** — for capturing non-linear interactions and giving feature importance rankings.

### 5. Evaluation
- 5-fold cross-validation on the training set
- Held-out test set for final metrics
- **ROC curves and AUC** as the primary metric (more informative than accuracy under class imbalance)
- **Confusion matrix, precision, recall, F1** for clinical interpretation
- **Feature importance** analysis for model explainability

## Results

| Model | AUC | Notes |
|---|---|---|
| Logistic Regression | ~0.73 | Stronger interpretability; baseline model |
| Random Forest | ~0.73 | Comparable AUC, better recall on positive class |

**Top predictors** (consistent across both models): age, systolic blood pressure, smoking status, cigarettes per day, and glucose.

## What I learned

- **MICE matters when variables are correlated.** Mean imputation flattened the distributions and degraded model performance in early experiments.
- **SMOTE should be applied inside the CV loop**, not before the train/test split — otherwise you leak synthetic information into validation folds.
- **AUC ≈ 0.73 is honest, not impressive.** Beating this would likely require richer features (lab time-series, genetics, family history) that the public Framingham dataset doesn't include. Reporting honest numbers matters more than chasing leaderboard wins.
- **Random Forest didn't beat Logistic Regression by much.** When features are mostly linear in the log-odds (which is common in clinical data), a simple model is often enough.

## References

- Dawber, T. R., Meadors, G. F., & Moore, F. E. (1951). Epidemiological approaches to heart disease: the Framingham Study.
- van Buuren, S., & Groothuis-Oudshoorn, K. (2011). mice: Multivariate imputation by chained equations in R.
- Chawla, N. V., et al. (2002). SMOTE: Synthetic minority over-sampling technique.

---

**Author:** Vinay Siddi · M.S. Data Science, University at Albany (2026)
**Contact:** vsiddi@albany.edu
