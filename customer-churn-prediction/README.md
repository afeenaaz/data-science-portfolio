# Telco Customer Churn Prediction

## Project Overview

Customer churn is a major challenge in the telecommunications industry, directly affecting revenue and customer lifetime value. This project develops a machine learning solution to identify customers at risk of leaving and support proactive, data-driven retention strategies.

## Business Objectives

- Identify key factors associated with customer churn.
- Predict customers at risk of leaving.
- Optimize churn detection while balancing precision and recall.
- Provide actionable insights for customer retention.

## Dataset

The project uses the IBM Telco Customer Churn dataset, containing 7,043 customer records with demographic information, subscription details, service usage, billing information and churn status. After data cleaning, 7,032 customer records were retained for analysis.

## Methodology

- **Data Preprocessing:** Data cleaning, categorical encoding and feature scaling.
- **Exploratory Data Analysis:** Customer demographics, contract types, service subscriptions and churn patterns.
- **Statistical Analysis:** Correlation analysis, multicollinearity detection and Variance Inflation Factor (VIF).
- **Model Development:** Logistic Regression, Random Forest and Gradient Boosting.
- **Model Evaluation:** Stratified five-fold cross-validation, precision, recall, F1-score and ROC-AUC.
- **Feature Selection:** Removal of TotalCharges to reduce multicollinearity.
- **Threshold Optimization:** Selection of a classification threshold of 0.30 using out-of-fold training predictions.

## Model Performance

Logistic Regression was selected for its predictive performance and interpretability.

| Metric | Default Threshold (0.50) | Optimized Threshold (0.30) |
|---|---:|---:|
| Accuracy | 80.31% | 74.56% |
| Precision | 64.56% | 51.48% |
| Recall | 57.49% | **74.60%** |
| F1 Score | 60.82% | 60.92% |
| ROC-AUC | 83.36% | 83.36% |

Threshold optimization achieved a **29.76% relative improvement in recall**, enabling the model to identify more customers at risk of churn, at the expense of lower precision.

## Key Business Insights

- Customers with shorter tenure exhibit higher churn risk.
- Month-to-month contracts are associated with higher churn.
- Fiber optic customers warrant further investigation into pricing and service satisfaction.
- Technical support and online security subscriptions are associated with lower churn risk.

## Business Recommendations

- Implement proactive retention campaigns targeting high-risk customers.
- Improve customer engagement during the early stages of subscription.
- Explore incentives for longer-term contracts.
- Investigate customer satisfaction among fiber optic subscribers.
- Conduct A/B tests to measure the effectiveness and profitability of retention strategies.

## Technologies Used

Python | Pandas | NumPy | Scikit-learn | Statsmodels | Matplotlib | Seaborn | Jupyter Notebook

## Limitations

The findings represent associations rather than causal relationships. Customer lifetime value and retention costs were unavailable, limiting profit-based threshold optimization. The test dataset was previously examined during baseline evaluation, limiting its independence as a final holdout.

## Conclusion

This project demonstrates how statistical analysis, interpretable machine learning and business-oriented model optimization can be combined to support customer retention decisions. Rather than maximizing accuracy alone, the final model prioritizes identifying at-risk customers and enabling targeted business interventions.

## Author

**Afeefa Naaz**  
MS in Data Science | Boston University
