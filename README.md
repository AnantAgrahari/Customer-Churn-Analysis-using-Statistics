# Customer Churn Analysis using Statistical Methods

## Project Overview
Customer churn directly impacts recurring revenue and long-term business growth.  
This project analyzes customer behavior using statistical techniques to identify key churn drivers and translate insights into actionable business strategies.

The focus is on **practical statistical reasoning**, **decision support**, and **clear business interpretation** rather than pure modeling.

---

## Dataset
- Telco Customer Churn Dataset
- Contains customer demographics, billing information, service usage, contract type, tenure, and churn status

---

## Tools & Technologies
- Python (Pandas, NumPy)
- SciPy (Hypothesis Testing)
- Matplotlib & Seaborn (Visualization)
- Statistical Analysis & Business Interpretation

---

## Analytical Approach
The analysis followed a structured, phase-wise statistical framework:

1. Data cleaning and type correction
2. Exploratory data analysis
3. Descriptive statistics (mean, median, standard deviation, quartiles)
4. Outlier analysis using IQR
5. Hypothesis testing (t-test, chi-square test)
6. Confidence interval estimation
7. Correlation analysis
8. Business insight generation and recommendations

---

## Key Business Insights

### 🔹 Pricing Impact on Churn
- Churned customers have **significantly higher monthly charges** compared to retained customers
- Statistical testing confirmed this difference is **not due to random variation**
- 95% confidence interval shows churned customers typically pay between **73.3 and 75.5**

**Business Implication:**  
Higher pricing increases churn risk among price-sensitive customers.

---

### 🔹 Contract Type & Churn Behavior
- Strong dependency found between contract type and churn
- Month-to-month customers show the **highest churn probability**

**Business Implication:**  
Contract structure is a critical lever for customer retention.

---

### 🔹 Tenure Influence
- Customers with **shorter tenure** are more likely to churn
- Longer tenure correlates with improved retention

**Business Implication:**  
Early-stage customer engagement is crucial to reduce churn.

---

### 🔹 Customer Segmentation Insight
High churn risk customers typically exhibit:
- Month-to-month contracts
- High monthly charges
- Low tenure

---

## Strategic Recommendations

- Introduce incentives to migrate month-to-month customers to long-term contracts
- Apply targeted pricing or bundled offers for high-charge customers
- Implement early-warning churn monitoring for new customers within the first 3–6 months
- Focus retention campaigns on statistically high-risk segments

---

## Project Outcome
This analysis demonstrates how statistical methods can support **data-driven decision making**, reduce customer churn, and protect recurring revenue through actionable insights rather than assumptions.

---


