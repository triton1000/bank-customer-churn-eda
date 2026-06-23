# Bank Customer Churn — Exploratory Data Analysis

## Overview
End-to-end EDA on a real-world bank customer churn dataset (10,000 rows from Kaggle) to identify key drivers of customer attrition.

## Tools
- Python (Pandas, NumPy)
- Matplotlib, Seaborn
- Jupyter Notebook

## Dataset
Bank Customer Churn Prediction Dataset — Kaggle  
10,000 rows · 14 features · Binary churn target

## Analysis Approach
1. Data loading and shape inspection
2. Missing value and duplicate check
3. Univariate analysis — distributions of key features
4. Bivariate analysis — churn vs. contract type, tenure, balance
5. Correlation heatmap
6. Business insight extraction

## Key Findings
- Customers with shorter tenure churn at significantly higher rates
- Month-to-month contract holders are the highest churn segment
- Balance and number of products are strong predictors of retention

## Files
| File | Description |
|------|-------------|
| `Bank_Customer_Churn_EDA.ipynb` | Full analysis notebook |
| `Bank Customer Churn Prediction.xlsx` | Raw dataset |
