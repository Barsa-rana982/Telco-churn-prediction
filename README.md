# Telco Customer Churn Prediction

An end-to-end machine learning project that predicts customer churn for a telecommunications company using the IBM Telco Customer Churn dataset.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Workflow](#workflow)
- [Key Findings](#key-findings)
- [Models & Evaluation](#models--evaluation)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)

---

## Overview

Customer churn — when a customer stops using a service — is a critical business problem in the telecom industry. This project builds and evaluates classification models to identify at-risk customers before they leave, enabling proactive retention strategies.

---

## Dataset

| Property | Details |
|---|---|
| Source | IBM Sample Dataset |
| File | `Telco-Customer-Churn.csv` |
| Records | ~7,043 customers |
| Target | `Churn` (Yes / No) |

**Features include:** customer demographics, account information (tenure, contract type, billing method), and subscribed services (phone, internet, streaming, etc.).

---

## Project Structure

```
IBM Sample Datasets/
├── Telco Customer Churn Prediction.ipynb   # Main analysis notebook
├── Telco-Customer-Churn.csv                # Raw dataset
└── README.md                               # This file
```

---

## Workflow

### 1. Load & Inspect Data
- Loaded dataset with `pandas`
- Inspected shape, data types, missing values, and duplicates

### 2. Data Cleaning & Preprocessing
- Stripped whitespace from column names
- Converted `TotalCharges` to numeric; dropped 11 rows with missing values
- Mapped `SeniorCitizen` (0/1) to readable labels (`No`/`Yes`)
- Dropped `customerID` (non-predictive unique identifier)
- Applied **One-Hot Encoding** to all nominal categorical features (`drop_first=True` to avoid multicollinearity)
- **Feature Engineering**: created `tenure_group` bins (0–12, 12–24, 24–48, 48–60, 60+ months) and one-hot encoded them; dropped original `tenure`

### 3. Exploratory Data Analysis (EDA)

| Question | Insight |
|---|---|
| Q1: Churn distribution | ~26.5% of customers churned |
| Q2: Contract type vs churn | Month-to-month customers churn most |
| Q3: Internet service vs churn | Fiber optic customers show highest churn |
| Q4: Gender vs churn | Minimal difference between male and female |
| Q5: Tenure vs churn | Shorter-tenure customers churn at higher rates |
| Q6: Numeric feature correlations | `MonthlyCharges` positively correlated with churn |

### 4. Statistical Testing

| Test | Variables | Result |
|---|---|---|
| **Chi-Square** (independence) | Contract type vs Churn | p < 0.05 → Significant relationship; month-to-month drives churn |
| **Welch's T-Test** | MonthlyCharges vs Churn status | p < 0.05 → Churned customers pay significantly higher monthly charges |

### 5. Predictive Modeling
- 80/20 stratified train/test split
- Feature scaling with `StandardScaler`
- Class imbalance addressed via `class_weight='balanced'`

---

## Models & Evaluation

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.721 | 0.485 | 0.781 | 0.598 | 0.829 |
| Decision Tree | 0.721 | 0.476 | 0.495 | 0.485 | 0.649 |
| Random Forest | 0.785 | 0.618 | 0.497 | 0.551 | 0.814 |
| KNN | 0.747 | 0.524 | 0.532 | 0.528 | 0.768 |
| Voting Classifier (LR + RF + KNN) | 0.768 | 0.556 | 0.620 | 0.587 | 0.821 |

> Metrics are on the held-out 20% test set (stratified split, `random_state=42`). **Logistic Regression** achieves the highest ROC-AUC (0.829) and recall (0.781) — valuable for catching at-risk customers — while **Random Forest** has the best overall accuracy (0.785). A confusion matrix for Random Forest is also generated in the notebook.

---

## Dependencies

```txt
pandas
numpy
matplotlib
seaborn
scipy
scikit-learn
```

Install all dependencies:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

---

## Getting Started

1. **Clone / download** this repository.
2. Ensure `Telco-Customer-Churn.csv` is in the same folder as the notebook.
3. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   ```
4. Install dependencies (see above).
5. Open `Telco Customer Churn Prediction.ipynb` in VS Code or JupyterLab and run all cells top-to-bottom.
