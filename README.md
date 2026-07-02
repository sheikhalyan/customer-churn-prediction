# 📉 Customer Churn Prediction

### Multi-classifier ML system predicting telecom customer churn with 6 benchmarked algorithms

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)

> A machine learning classification project predicting whether telecom customers will churn (cancel their subscription), benchmarking 6 classifiers head-to-head on the same dataset to identify the best-performing approach.

---

## Problem Statement

Customer churn — when subscribers cancel or stop using a service — is one of the most costly problems in the telecom industry. Identifying at-risk customers before they leave allows companies to intervene proactively with targeted retention strategies.

This project builds and compares 6 classification models to predict churn from customer demographics, service usage, contract type, and billing behavior.

---

## Dataset

**Telecom Customer Churn Dataset** (`Customer-Churn-DS.csv`)

Key features analyzed:
- **Demographics:** Gender, Senior Citizen status, Partner, Dependents
- **Services:** Phone, Multiple Lines, Internet Service, Online Security, Streaming TV/Movies
- **Account:** Contract type (Month-to-month, One year, Two year), Paperless Billing, Payment Method
- **Financial:** Monthly Charges, Total Charges
- **Tenure:** How long the customer has been with the company

**Target:** `Churn` — Yes / No

---

## Exploratory Data Analysis

Key questions answered through visualization:

- **Churn distribution** — overall churn rate across the dataset
- **Contract type vs churn** — month-to-month customers churn significantly more
- **Tenure vs churn** — newer customers churn at a much higher rate
- **Monthly charges vs churn** — higher charges correlate with higher churn
- **Payment method distribution** — understanding how customers prefer to pay
- **Internet service type vs churn** — fiber optic customers show higher churn
- **Demographics** — gender, senior citizen status, and dependents vs churn

---

## Models Compared

Six classifiers trained and evaluated on a consistent train/test split using label-encoded features:

| Model | Notes |
|-------|-------|
| **Gradient Boosting Machine (GBM)** | Ensemble boosting — typically top performer on tabular data |
| **Random Forest** | Ensemble bagging — robust to noise and overfitting |
| **Decision Tree** | Interpretable baseline, prone to overfitting |
| **Support Vector Machine (SVC)** | Effective in high-dimensional spaces |
| **K-Nearest Neighbors (KNN)** | Instance-based, sensitive to feature scaling |
| **Logistic Regression** | Linear baseline — fast and interpretable |

Evaluation metrics used: Accuracy, Precision, Recall, F1-Score, Classification Report

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | Python |
| **ML Framework** | scikit-learn |
| **Data Manipulation** | pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Environment** | Jupyter Notebook / Google Colab |

---

## Project Structure

```
customer-churn-prediction/
│
├── customer-churn-prediction.ipynb   # Full analysis + model comparison notebook
├── Customer-Churn-DS.csv             # Dataset
└── README.md
```

---

## Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook or Google Colab

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/sheikhalyan/customer-churn-prediction.git
   cd customer-churn-prediction
   ```

2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open the notebook
   ```bash
   jupyter notebook customer-churn-prediction.ipynb
   ```

2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open the notebook
   ```bash
   jupyter notebook customer-churn-prediction.ipynb
   ```

---

## Why This Problem Matters for Fintech

Customer churn prediction in telecom is structurally identical to churn problems in banking and fintech — predicting which customers will close accounts, stop using credit cards, or switch to a competitor. The same ML techniques (ensemble methods, feature engineering on behavioral/demographic data, class imbalance handling) apply directly to banking retention use cases, making this a directly transferable skill set.

---

## Author

**Sheikh Alyan** — BS Computer Science, PAF-KIET

[![GitHub](https://img.shields.io/badge/GitHub-@sheikhalyan-181717?style=flat-square&logo=github)](https://github.com/sheikhalyan)
