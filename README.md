---

# Credit Risk & Loan Default Analysis using Python and Power BI

---

## Introduction

This project addresses a vital challenge faced by financial institutions:

**minimizing loan defaults and Non-Performing Assets (NPAs)** through data-driven decision-making. By harnessing advanced analytics 
with Python and powerful visualization with Power BI, we aim to:

- Identify high-risk borrowers
- Understand key drivers of loan default
- Provide actionable insights to lenders for better risk management

---
## PROJECT WORKFLOW
Raw Data → Data Cleaning (Python) → Feature Engineering → Export → Power BI → Dashboard → Insights

## Business Problem

- **Significant losses** due to loan defaults and NPAs
- The need for **early identification** of high-risk borrowers
- Understanding **factors influencing default** behavior
- Supporting **data-driven lending decisions** to optimize portfolio quality

---

## Approach

### 1. Data Preparation (Python)

- Cleaned a large-scale loan dataset (~100,000 records)
- Addressed missing values and inconsistent data formats
- Transformed interest rates and employment data into analyzable formats
- Defined target variable (`loan_status`) as:
  - **1 = Charged Off (Default)**
  - **0 = Fully Paid (Non-default)**

```python
import pandas as pd

# Load dataset
df = pd.read_csv("accepted_2007_to_2018Q4.csv", low_memory=False)

# Data cleaning steps
df['int_rate'] = df['int_rate'].astype(str).str.replace('%', '', regex=False).astype(float)
df['earliest_cr_line'] = pd.to_datetime(df['earliest_cr_line'], format='%b-%Y', errors='coerce')
```

### 2. Feature Engineering

- Created **Loan-to-Income Ratio** to evaluate borrower leverage
- Calculated **Credit History Length** from earliest credit lines
- Segmented borrowers into **Income Groups**
- Developed a **High-Risk Flag** based on financial thresholds

```python
# Create Loan-to-Income Ratio
df['loan_income_ratio'] = df['loan_amnt'] / (df['annual_inc'] + 1)

# Derive Credit History in Years
df['credit_history_years'] = (pd.Timestamp('today') - df['earliest_cr_line']).dt.days / 365

# Segment Income
df['income_group'] = pd.cut(df['annual_inc'], bins=[0, 30000, 70000, 150000, 1e6],
                            labels=['Low', 'Medium', 'High', 'Very High'])

# Flag High-Risk Loans
df['high_risk_flag'] = ((df['loan_income_ratio'] > 0.3) & (df['int_rate'] > 13)).astype(int)
```

### 3. Data Modeling & Visualization (Power BI)

- Applied structured data modeling techniques
- Designed KPI dashboards with interactive filters
- Developed DAX measures for:
  - **Default Rate**
  - **Risk Segmentation**
  - **Financial Metrics**

---

## Key Insights

- **Low-income borrowers** exhibit the highest default rates (~25%)
- The **credit grade (E–G)** is the strongest predictor of default
- **Small business loans** tend to have higher default probabilities
- A **higher loan-to-income ratio** significantly increases default risk
- Even high-income borrowers may default if their **credit grade is low**

---

## Business Recommendations

- Implement **risk-based pricing** for lower credit grades
- Enforce **stricter approval criteria** for:
  - Applicants with **high loan-to-income ratios**
  - **Small business loans**
- Prioritize **credit grade** over income during risk assessments
- **Proactively monitor** high-risk segments to reduce NPAs

---

## Outcome

- Built an end-to-end **credit risk analysis solution**
- Enabled identification of **high-risk borrower segments**
- Provided actionable insights for **risk-based lending strategies**
- Demonstrated integration of **analytics, finance domain knowledge, and visualization**

---

## Key Skills Demonstrated

- Data Cleaning & Transformation
- Feature Engineering
- Risk Analytics & Segmentation
- Data Visualization & Storytelling
- Business Insight Generation

---

## Dashboard Preview

![Dashboard](images/dashboard.png)

---

## Tools & Technologies

- **Python** (Pandas, NumPy) for data cleaning and feature engineering
- **Power BI** (DAX, dashboards) for interactive visualization
- **Data Preparation & Analysis** to support strategic decision-making

---

## Future Enhancements

- Develop ML models to predict loan default probability
- Integrate real-time risk scoring
- Enhance dashboard with predictive insights

---

## Getting Started

*(Optional: Include setup instructions, environment configuration, or access details for dashboards)*

---

## Contact

**Sumanth RP**  
Email: sumanthrp.info@gmail.com  
LinkedIn: https://www.linkedin.com/in/sumanthrp/  
