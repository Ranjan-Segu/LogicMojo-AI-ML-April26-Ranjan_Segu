# Loan Default Risk: Exploratory Data Analysis

Logic Mojo EDA case study. The goal is to find the variables that best separate clients with payment difficulties from all other clients, so a lender can reduce risk without rejecting capable applicants.

## Contents

- `EDA_Risk_analytics_in_banking_and_financial_services.ipynb`: the full analysis in Python (code, plots and explanations)
- `EDA - Risk analytics in banking and financial services.pdf`: summary presentation of the findings
- `EDA - Risk analytics in banking and financial services presentation.pptx` : summary presentation of the findings in powerpoint
- - `columns_description.csv`: data dictionary describing every column
- `Logic Mojo EDA assignment`: the original assignment brief from Logic Mojo

## Approach

1. Data cleaning: dropped columns with over 40% missing values, imputed the rest (median for numeric, mode or "Unknown" for categorical), and treated placeholder values as missing
2. Outlier detection (IQR rule, outliers kept)
3. Class imbalance check
4. Univariate, segmented and bivariate analysis
5. Top 10 correlations for each TARGET group
6. Analysis of previous applications

## Key findings

- 8.07% of clients had payment difficulties (about 11.4 : 1 imbalance)
- Occupation, age, housing type, education and previous refusals separate the groups most
- Loan size and the correlations between variables explain little by themselves

## Data

The data files (`application_data.csv`, `previous_application.csv`, `columns_description.csv`) were provided by Logic Mojo and are not included because of their size. To run the notebook, place them in the same Google Drive folder or upload them in Colab.

## How to run

Open the notebook in Google Colab, upload or mount the three data files, and run all cells in order.

[Open in Colab](https://colab.research.google.com/github/Ranjan-Segu/LogicMojo-AI-ML-April26-Ranjan_Segu/blob/main/Assignments/EDA - Risk analytics in banking and financial services/EDA_Risk_analytics_in_banking_and_financial_services.ipynb)

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn
