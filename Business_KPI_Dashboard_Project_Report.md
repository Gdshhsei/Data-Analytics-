# Business KPI Dashboard — Submission Report

## 1. Project Title
**Business KPI Dashboard: Churn, Retention & Revenue Risk Analysis**

## 2. Objective
Turn clean customer data into decision-ready KPIs and readable visualizations that explain:
- Customer churn rate
- Customer retention rate
- Annual revenue at risk
- Customer tenure segments
- Churn patterns by contract and payment method

## 3. Dataset
A synthetic telecom-style customer dataset containing **1,000 customers** was created for this academic/project demonstration.

Key fields:
- Customer ID
- Contract
- Tenure (months)
- Tenure Band
- Payment Method
- Monthly Charges
- Total Charges
- Churn
- Annual Revenue at Risk

## 4. KPI Definitions
| KPI | Definition |
|---|---|
| Churn Rate | Churned customers ÷ total customers × 100 |
| Retention Rate | 100% − churn rate |
| Annual Revenue at Risk | Sum of monthly charges × 12 for churned customers |
| Average Tenure | Mean customer tenure in months |
| Customer Segment | Customers grouped by contract, payment method and tenure |

## 5. Current Dashboard Results
- **Total customers:** 1,000
- **Churned customers:** 131
- **Churn rate:** 13.1%
- **Retention rate:** 86.9%
- **Annual revenue at risk:** $54,442
- **Average tenure:** 36.7 months
- **Average monthly charge:** $33.15

## 6. Dashboard Features
1. Contract filter
2. Tenure filter
3. Payment-method filter
4. Churn-rate KPI
5. Retention-rate KPI
6. Annual revenue-risk KPI
7. Churn rate by contract
8. Churn rate by payment method
9. Customer mix by tenure
10. Revenue risk by contract
11. Highest-risk customer table

## 7. Business Interpretation
The dashboard is designed to help management identify segments that require retention attention. Month-to-month customers, shorter-tenure customers and customers using higher-risk payment segments can be compared quickly. Revenue-at-risk prioritizes churned customers with higher recurring charges.

## 8. Recommendations
- Target month-to-month customers with retention offers before renewal.
- Create onboarding interventions for customers in the first 12 months.
- Investigate payment-method segments with elevated churn.
- Prioritize high-monthly-charge churners because they contribute more revenue risk.
- Monitor the dashboard regularly to identify changes in churn and retention.

## 9. Tools Used
- Microsoft Excel / spreadsheet dashboard
- HTML, CSS and JavaScript interactive dashboard
- Python (Pandas/NumPy) for dataset preparation

## 10. Deliverables
- `Business_KPI_Dashboard_Submission.xlsx` — spreadsheet workbook with customer data, KPIs, summaries and charts.
- `Business_KPI_Dashboard.html` — interactive browser dashboard with filters.
- `Business_KPI_Dashboard_Project_Report.md` — submission report and methodology.

**Submission note:** The HTML dashboard can be opened directly in a browser. The Excel workbook provides the supporting dataset and calculations.
