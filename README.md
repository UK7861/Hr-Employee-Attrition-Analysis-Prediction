# HR Employee Attrition Analysis and Prediction

## Project Overview
This project analyzes employee attrition patterns and builds a machine learning model to identify employees at risk of leaving. It combines EDA, predictive modeling, and business-ready risk segmentation for HR action planning.

## Business Problem
The HR team needs to understand why employees leave and which profiles have higher attrition risk. The objective is to generate actionable insights and a usable risk-prioritization output.

## Dataset
- IBM HR Attrition style dataset
- Rows: 1,470
- Target: `Attrition` (`Yes/No`)

## Workflow
1. Data understanding and profiling
2. Data cleaning and feature preparation
3. KPI analysis
4. EDA by overtime, job role, travel, and tenure
5. Visualization of key attrition drivers
6. Model training and comparison
7. Risk segmentation and HR action plan output

## Key Findings
- Overtime employees show significantly higher attrition.
- Early-tenure employees have the highest attrition risk.
- Attrition varies strongly by job role.
- Travel load is associated with elevated attrition risk.

## Model Summary
- Balanced Logistic Regression selected as final model due to stronger attrition recall.
- Random Forest had higher overall accuracy but weaker attrition detection.

## Business Outputs
- Employee risk segmentation (`High/Medium/Low`)
- Top high-risk employee review list
- Risk-band action plan for HR intervention

## Files Included
- `HR_Employee_Attrition_Analysis_and_Prediction.ipynb`
- `HR_Employee_Attrition_Analysis_and_Prediction.html`
- `hr_attrition_risk_segmentation.csv` (if generated)
- `top20_high_risk_employees_for_hr_review.csv` (if generated)

