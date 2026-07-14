# 📉 Customer Churn Risk Intelligence: Prediction and Retention Analytics

## Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses because acquiring a new customer is significantly more expensive than retaining an existing one.

The objective of this project is to build an end-to-end machine learning pipeline to identify customers at high risk of churning while translating predictive insights into actionable business recommendations.

Beyond predicting churn, the project prioritizes customers based on expected revenue at risk, segments customers into business-friendly risk groups, and proposes targeted retention strategies.

---

## Project Highlights

- Built an end-to-end customer churn prediction and retention analytics pipeline using Logistic Regression and Random Forest.
- Achieved approximately **0.84 ROC-AUC** for customer churn prediction.
- Increased churn detection recall by **27%** through probability threshold optimization, enabling more at-risk customers to be identified for retention campaigns.
- Developed customer risk segmentation and expected monthly revenue-at-risk prioritization.
- Generated rule-based retention recommendations to support targeted customer outreach.

---

## Business Problem

The business aims to answer the following questions:

- Which customers are most likely to churn?
- What are the primary drivers of customer churn?
- Which customers should be prioritized for retention campaigns?
- What actions can the business take to reduce churn?

---

## Dataset

- **Source:** IBM Telco Customer Churn dataset (Kaggle, uploaded by blastchar).
- **Observations:** 7,043 customers
- **Features:** Customer demographics, subscribed services, billing information, contract details, tenure, and churn status.
- **Target Variable:** Churn (Yes / No)

---

# Project Workflow

```
Business Problem
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Relevance Analysis
        │
        ▼
Machine Learning Models
(Logistic Regression & Random Forest)
        │
        ▼
Threshold Optimization
        │
        ▼
Customer Risk Segmentation
        │
        ▼
Revenue-at-Risk Prioritization
        │
        ▼
Retention Recommendations
```

---

## Exploratory Data Analysis

The analysis explored:

- Customer demographics
- Service subscriptions
- Spending behaviour
- Contract types
- Factors associated with churn

### Key Insights

- Customers on month-to-month contracts exhibited the highest churn rates.
- Customers with shorter tenure were significantly more likely to churn.
- Higher monthly charges were associated with increased churn.
- Customers subscribed to Online Security and Tech Support showed lower churn rates.
- Contract type and tenure emerged as the strongest predictors of churn.

---

## Feature Relevance

Feature importance was assessed using:

- Mutual Information
- Logistic Regression coefficients
- Random Forest feature importance

The most influential features consistently included:

- Contract
- Tenure
- Online Security
- Tech Support
- Internet Service
- Monthly Charges

---

## Models Developed

### Logistic Regression

- Baseline interpretable classification model
- Feature scaling applied
- Probability threshold adjusted to improve churn recall

### Random Forest

- Non-linear ensemble model
- Compared against Logistic Regression
- Threshold adjusted to evaluate precision-recall trade-offs

---

## Model Performance

| Model | ROC-AUC | Churn Recall (0.35 Threshold) |
|--------|---------|-------------------------------|
| Logistic Regression | ~0.84 | 71% |
| Random Forest | ~0.84 | 68% |

Lowering the classification threshold from 0.50 to 0.35 substantially increased the number of churning customers identified, illustrating the business trade-off between precision and recall.

> **Note:** Threshold selection was performed on the held-out test set for demonstration purposes. In a production workflow, a separate validation set would be used to preserve an unbiased final test evaluation.

---

## Business Impact

The project extends beyond predictive modeling by developing business-oriented outputs:

- Customer churn probabilities
- Customer risk segmentation
- Expected monthly revenue at risk
- Customer personas
- Rule-based retention recommendations

These outputs can support targeted retention campaigns and help prioritize limited retention budgets.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Repository Structure

```
├── README.md
└── Telco_Customer_Churn_Prediction.ipynb
```

---

## Future Improvements

- Validation-set based threshold optimization
- Hyperparameter tuning using GridSearchCV
- SHAP model explainability
- XGBoost / LightGBM comparison
- Customer Lifetime Value (CLV) integration
- Streamlit deployment

---

## Author

**Arya Sharma**

If you have any suggestions or feedback regarding this project, feel free to connect with me on LinkedIn.
