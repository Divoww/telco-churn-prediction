# Predicting Customer Churn in a Telecom Company

Built a predictive model using Logistic Regression to predict churn in a telecom company with testing ROC-AUC = 0.75 and translated it into business value with increased revenues through directed targeting.

---

## Objective

Retaining an existing customer costs significantly less than acquiring a new one and ensures long run revenue. The objective is to successfully identify the customers who are most likely to churn for increased retention and ROI.

---

## Dataset Overview

- **Source** - IBM's fictional dataset
- **Dataset Size** - 7043
- **Target Variable** - Churn (Yes/No)
- **Churn Rate** - 26.53%
- **Features include:**
 - Demographics (Senior Citizen, Partner, Dependents)
 - Service Subscriptions (Phone, Internet, Streaming, etc.)
 - Billing Details (Monthly Contract, Tenure)

---

## Methodology

### Exploratory Data Analysis
- Analyzed Demographics
- Analyzed Tenure
- Analyzed Phone Service and Multiple Lines
- Analyzed Monthly Charges
- Analyzed Contract Type

#### Key Findings
- Lower Tenure strongly correlates with Churn probability
- Higher Monthly Charges are associated with increased churn likelihood
- Month-to-month contracts have highest churn risk

### Data Preprocessing
- No missing values or duplicates were found during data cleaning
- Encoding categorical variables using Ordinal Encoder
- Encoding Internet Service and Payment Method using One Hot Encoder
- Encoding labels through mapping
- Feature scaling numerical variables using Standard Scaler

## Model Selection

### Models Evaluated
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

#### Evaluation Metric - ROC-AUC score
Logistic Regression with `class_weight = 'balanced'` gave the highest ROC-AUC Score mean using 10 fold stratified cross validation. Due to its superior ranking performance, Logistic Regression was selected as the final model.

---

## Model Performance

- **Mean 10-fold CV ROC-AUC** - 0.8447 ± 0.0141
- **Testing ROC-AUC Score** - 0.7537

This model demonstrates solid ranking ability while maintaining generalization on unseen data.

---

## Business Impact Analysis

- The Cumulative Gains Curve shows the percentage of customers targeted vs the percentage of churners captured.
- If the company randomly targets 20% of customers for its retention campaign, it will likely be able to capture only 20% of total churners.
- However, if the company targets 20% Highest Risk Customers (as predicted by the model), it will be able to capture around 50% of total churners.
- This can significantly drive revenue, increase customer lifetime value, and give a solid ROI. 

---

## Tech Stack

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## Future Improvements

- Cost Sensitive Optimization
- Incorporating Customer Lifetime Value (CLV)
- Gradient Boosting / XG Boost Comparison
- Deployement ready pipeline refactoring


---

## Project Structure
```text
telco-churn-prediction/
│
├── notebook.ipynb
├── EDA.ipynb
├── README.md
└── requirements.txt
```

---

## Conclusion

This model demonstrates complete end-to-end churn pipeline including-

- Proper preprocessing and encoding
- Stratified cross validation
- Logistic Regression model with class imbalance handling
- Model evaluation by ROC-AUC score
- Business oriented performance measure
- Actionable insights for targeted retention campaigns

The model shows practical utility for real world customer retention strategy