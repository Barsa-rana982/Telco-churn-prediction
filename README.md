# Telco Customer Churn — Prediction & Power BI Report

An end-to-end analysis of customer churn for a telecommunications company using the IBM Telco Customer Churn dataset, covering both **predictive modelling in Python** and a **business-facing Power BI report**.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Part 1 — Python: Workflow](#part-1--python-workflow)
- [Part 1 — Models & Evaluation](#part-1--models--evaluation)
- [Part 2 — Power BI Report](#part-2--power-bi-report)
- [Key Findings](#key-findings)
- [Dependencies](#dependencies)
- [Getting Started](#getting-started)

---

## Overview

Customer churn — when a customer stops using a service — is a critical business problem in the telecom industry. This project approaches it from two directions:

1. **Prediction** — classification models that identify at-risk customers before they leave.
2. **Explanation** — an interactive Power BI report that shows *which* segments are leaving and what that costs, so the finding can be acted on by people who don't read notebooks.

The two halves answer different questions. The models answer *"is this customer likely to leave?"*. The report answers *"where should we spend the retention budget?"*.

---

## Dataset

| Property | Details |
|---|---|
| Source | IBM Sample Dataset |
| File | `Telco-Customer-Churn.csv` |
| Records | 7,043 customers |
| Columns | 21 (18 categorical, 3 numeric) |
| Target | `Churn` (Yes / No) |
| Grain | One row per customer — a **snapshot**, not a time series |

**Features include:** customer demographics, account information (tenure, contract type, billing method), and subscribed services (phone, internet, streaming, etc.).

> **Limitation worth stating up front:** there is no date column in this dataset. Every figure here is a single point-in-time snapshot. Nothing in this project is a trend, and any "churn over time" chart built on this data would be fabricated.

---

## Project Structure

```
.
├── Telco Customer Churn Prediction.ipynb   # Python analysis & modelling
├── Telco-Customer-Churn.csv                # Raw dataset
├── telco_churn_dashboard.pbix              # Power BI report
├── Overview.png                            # Report screenshot — page 1
├── wholeaves.png                           # Report screenshot — page 2
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Part 1 — Python: Workflow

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
| Q1: Churn distribution | 26.5% of customers churned |
| Q2: Contract type vs churn | Month-to-month customers churn most |
| Q3: Internet service vs churn | Fiber optic customers show highest churn |
| Q4: Gender vs churn | Minimal difference between male and female |
| Q5: Tenure vs churn | Shorter-tenure customers churn at higher rates |
| Q6: Numeric feature correlations | `MonthlyCharges` positively correlated with churn |

### 4. Statistical Testing

| Test | Variables | Result |
|---|---|---|
| **Chi-Square** (independence) | Contract type vs Churn | p < 0.05 → significant relationship; month-to-month drives churn |
| **Welch's T-Test** | MonthlyCharges vs Churn status | p < 0.05 → churned customers pay significantly higher monthly charges |

### 5. Predictive Modeling
- 80/20 stratified train/test split
- Feature scaling with `StandardScaler`
- Class imbalance addressed via `class_weight='balanced'`

---

## Part 1 — Models & Evaluation

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.721 | 0.485 | 0.781 | 0.598 | **0.829** |
| Decision Tree | 0.721 | 0.476 | 0.495 | 0.485 | 0.649 |
| Random Forest | **0.785** | 0.618 | 0.497 | 0.551 | 0.814 |
| KNN | 0.747 | 0.524 | 0.532 | 0.528 | 0.768 |
| Voting Classifier (LR + RF + KNN) | 0.768 | 0.556 | 0.620 | 0.587 | 0.821 |

> Metrics are on the held-out 20% test set (stratified split, `random_state=42`). **Logistic Regression** achieves the highest ROC-AUC (0.829) and recall (0.781) — valuable for catching at-risk customers, since a missed churner costs more than a wasted retention call — while **Random Forest** has the best overall accuracy (0.785). A confusion matrix for Random Forest is also generated in the notebook.

---

## Part 2 — Power BI Report

`telco_churn_dashboard.pbix` — a two-page interactive report built on the same dataset.

### Page 1 — Overview

![Power BI overview page](Overview.png)

Four KPI cards, four churn-rate breakdowns with the values shown on the bars, a labelled 26.5% overall-average line on the contract chart, and cross-filtering slicers on contract, internet service and senior-citizen status.

### Page 2 — Who Leaves

![Power BI detail page](wholeaves.png)

A conditionally-formatted matrix of contract × internet service — where the worst cell, month-to-month on fibre, reaches 54.6% — a customer-level detail table, and a scatter of tenure against monthly charges coloured by whether the customer left, titled with its finding: *Newer customers with higher bills leave more*. The scatter shows the risk as a gradient rather than a clean segment boundary.

### Data preparation (Power Query)

All cleaning is done as recorded, repeatable steps rather than manual edits, so the report refreshes cleanly when the source file changes.

| Issue found | Decision | Reasoning |
|---|---|---|
| `TotalCharges` had 11 blank values and imported as text | Replaced blanks with `0`, then typed as decimal | Every blank belongs to a customer with `tenure = 0` — signed up, not yet billed. Zero is the true value; an average would invent revenue |
| `SeniorCitizen` stored as 0/1 | Converted to Yes/No, original column removed | A 0/1 column can be silently summed by a visual, producing a meaningless number |
| Six service columns used three values (`Yes` / `No` / `No internet service`) | Collapsed to Yes/No | The third state is already captured by `InternetService = "No Internet"`; leaving it splits every bar chart into three bars instead of two |
| `InternetService` used a bare `No` | Replaced with `No Internet` | On a chart or table heading, "No" on its own doesn't tell the reader what is missing |
| Tenure needed grouping | Added `Tenure Band` plus a hidden integer sort column | Text bands sort alphabetically — "13–24" would appear before "0–12" without an explicit sort order |
| Numeric columns defaulted to Sum | Set to *Don't summarize*; aggregation chosen per visual | Prevents `SUM(tenure)` = 227,900 months appearing on a chart as if it meant something |

> **Note on a deliberate difference:** the notebook **drops** the 11 rows with missing `TotalCharges`; the Power BI model **keeps** them with a value of 0. Dropping is defensible for modelling (those rows carry no billing history to learn from), but a business report that silently loses 11 real customers is not. The two artefacts therefore differ by 11 rows, on purpose.

### DAX measures

```dax
Total Customers      = DISTINCTCOUNT(Customers[Customer ID])
Churned Customers    = SUM(Customers[Churn Flag])
Churn Rate           = DIVIDE([Churned Customers], [Total Customers], 0)
Monthly Revenue      = SUM(Customers[Monthly Charges])
Monthly Revenue Lost = CALCULATE([Monthly Revenue], Customers[Churn] = "Yes")
Avg Tenure           = AVERAGE(Customers[Tenure Months])
Overall Churn Rate   = CALCULATE([Churn Rate], ALL(Customers))
```

`Monthly Revenue Lost` sums the monthly charges of customers who have **already churned**. It is money already gone, not a forecast.

`Overall Churn Rate` uses `ALL()` to strip the visual's filters, giving a fixed 26.5% population benchmark. It drives the reference line on the contract chart, so every bar is read against the population rather than only against its neighbours.

### Validation

The report was checked against values computed independently from the source CSV before being considered finished:

| Check | Expected | Report |
|---|---|---|
| Total customers | 7,043 | ✅ |
| Churned customers | 1,869 | ✅ |
| Churn rate | 26.54% | ✅ |
| Monthly revenue | $456,116.60 | ✅ |
| Monthly revenue lost | $139,130.85 | ✅ |
| Avg tenure — churned | 18.0 months | ✅ |
| Avg tenure — retained | 37.6 months | ✅ |

---

## Key Findings

**1. Contract type is the dominant driver.**

| Contract | Churn rate | Customers |
|---|---|---|
| Month-to-month | 42.7% | 3,875 |
| One year | 11.3% | 1,473 |
| Two year | 2.8% | 1,695 |

Month-to-month customers churn at **15× the rate** of two-year contracts, and they are 55% of the customer base.

**2. Risk is concentrated in the first year.**

| Tenure | Churn rate | Customers |
|---|---|---|
| 0–12 months | 47.4% | 2,186 |
| 13–24 months | 28.7% | 1,024 |
| 25–48 months | 20.4% | 1,594 |
| 49–72 months | 9.5% | 2,239 |

Nearly half of all customers in their first year leave. Retention effort spent after month 24 is spent on the wrong people.

**3. The compound segment is where the money is.**

Month-to-month **+** fibre optic **+** electronic check = **1,307 customers churning at 60.4%**. That is 19% of the customer base producing a disproportionate share of the loss. Across all 1,869 churned customers, **$139,130.85 of monthly revenue was lost — 30.5% of total monthly revenue**. That share is higher than the 26.5% churn rate because churners pay more on average ($74.44) than customers who stay ($61.27).

**4. Correlation is not causation here.**

Electronic check shows the highest churn of any payment method (45.3%), but it is almost certainly a *marker* for month-to-month customers rather than a cause. Customers who haven't committed to a contract also tend not to commit to automatic payment. The actionable lever is the contract, not the payment method.

**5. Some variables carry no signal.**

Gender splits 26.9% (female) vs 26.2% (male) — effectively no difference. It is deliberately excluded from the report rather than shown as a flat chart, since a visual that says nothing still costs the reader attention.

### Recommendation

Target month-to-month fibre customers within their first 12 months with contract-conversion offers. Moving even a fifth of the highest-risk 1,307 customers onto annual contracts would protect roughly **$11,000 of monthly revenue** (261 customers × the 49-point gap between 60.4% and the 11.3% one-year churn rate × $87.18 average monthly charge). This is an upper-end estimate: it assumes the contract itself causes customers to stay, which this snapshot data cannot prove.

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

The Power BI report requires **Power BI Desktop** (free, Windows only).

---

## Getting Started

### Python analysis

1. **Clone / download** this repository.
2. Ensure `Telco-Customer-Churn.csv` is in the same folder as the notebook.
3. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   ```
4. Install dependencies (see above).
5. Open `Telco Customer Churn Prediction.ipynb` in VS Code or JupyterLab and run all cells top-to-bottom.

### Power BI report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Open `telco_churn_dashboard.pbix`.
3. If the data source path needs updating: **Home → Transform data → Data source settings** and point it at your local copy of `Telco-Customer-Churn.csv`.
4. The Applied Steps pane in Power Query shows every cleaning step, and `_Measures` holds all DAX.
