# Task 4: Predicting Insurance Claim Amounts

## Overview
This project aims to predict medical insurance charges using personal and health-related information. A Linear Regression model with Polynomial Features was used to capture relationships between input variables and insurance costs.

## Dataset
**Medical Cost Personal Dataset**

Features:
- Age
- Sex
- BMI
- Children
- Smoker
- Region

Target:
- Insurance Charges

## Project Steps
- Data Cleaning and Preprocessing
- Categorical Feature Encoding
- Exploratory Data Analysis (EDA)
- Feature Correlation Analysis
- Linear Regression Model Training
- Model Evaluation using MAE and RMSE

## Results

| Metric | Value |
|----------|----------|
| MAE | 2844.99 |
| RMSE | 4564.67 |

## Key Insights
- Insurance charges generally increase with age.
- Higher BMI is associated with higher medical costs.
- Smoking status has the strongest impact on insurance charges.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

## Conclusion
A regression model was successfully developed to estimate medical insurance charges. The analysis showed that age, BMI, and smoking status significantly influence insurance costs. The model achieved satisfactory performance with an MAE of 2844.99 and an RMSE of 4564.67, making it a reliable baseline solution for insurance cost prediction.

## Author: Ali
Task: Task 4 – Predicting Insurance Claim Amounts
Domain: Machine Learning / Regression Analysis