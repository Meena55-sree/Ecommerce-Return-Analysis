# E-Commerce Return Rate Reduction Analysis

## Project Overview
This project analyses e-commerce order returns to understand return patterns, identify factors associated with returns, and predict potentially high-risk orders using data analytics and machine learning.

## Objectives
- Analyse e-commerce order and return patterns.
- Identify categories and channels with higher return rates.
- Understand common reasons for product returns.
- Build a Logistic Regression model to estimate return risk.
- Create an interactive Power BI dashboard for monitoring returns.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Power BI
- GitHub

## Project Workflow
1. Data collection and loading
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Logistic Regression model development
5. Return risk score calculation
6. Power BI dashboard development

## Key Findings
- Total orders analysed: 1,000
- Returned orders: 102
- Overall return rate: 10.2%
- High-risk orders identified: 188 using an illustrative 20% risk-score threshold.

## Dashboard
The Power BI dashboard includes:
- Total Orders
- Returned Orders
- Return Rate
- High-Risk Orders
- Category-wise returns
- Return reasons
- Sales channel analysis
- Monthly return trends
- High-risk order details

## Project Structure
- `data/` – Cleaned dataset and high-risk order data
- `notebooks/` – Python analysis notebook
- `dashboard/` – Power BI dashboard and screenshot
- `README.md` – Project documentation

## Limitations
The risk categories use an illustrative threshold and have not been business-validated. The model also uses customer rating as a feature, which may not be available before a return occurs. Further validation and feature improvements are needed before real-world deployment.

## Conclusion
This project demonstrates how Python, machine learning, and Power BI can be combined to analyse e-commerce returns and support data-driven decisions to reduce return risk.