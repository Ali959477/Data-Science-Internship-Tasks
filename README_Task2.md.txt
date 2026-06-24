# Credit Risk Prediction

## Project Overview

This project aims to predict whether a loan applicant is likely to default on a loan using machine learning techniques. The Loan Prediction Dataset was used to perform data preprocessing, exploratory data analysis (EDA), model training, and evaluation.

## Dataset

* Dataset: Loan Prediction Dataset
* Source: Kaggle
* Target Variable: Loan_Status

## Objectives

* Handle missing values and clean the dataset.
* Perform Exploratory Data Analysis (EDA).
* Visualize important features such as Loan Amount, Applicant Income, and Education.
* Train machine learning models for prediction.
* Evaluate model performance using Accuracy and Confusion Matrix.

## Data Preprocessing

The following preprocessing steps were performed:

* Handled missing values.
* Treated outliers.
* Encoded categorical variables.
* Scaled numerical features where required.
* Applied SMOTE to address class imbalance.

## Exploratory Data Analysis

Several visualizations were created to understand the dataset:

* Applicant Income Distribution
* Loan Amount Distribution
* Education-wise Analysis
* Box Plots for Outlier Detection
* Scatter Plots for Feature Relationships

## Machine Learning Models

The following classification models were trained and evaluated:

1. Logistic Regression
2. Decision Tree Classifier

## Model Evaluation

Models were evaluated using:

* Accuracy Score
* Confusion Matrix

### Best Performing Model

The Decision Tree Classifier achieved the best performance and was selected as the final model for this project.

## Results

* Successfully cleaned and prepared the dataset.
* Performed feature analysis through visualizations.
* Improved class balance using SMOTE.
* Built and evaluated classification models.
* Achieved reliable prediction performance using Decision Tree.

## Conclusion

This project successfully applied data preprocessing, feature engineering, visualization, and machine learning techniques to predict loan approval risk. Missing values and outliers were handled appropriately, while SMOTE was used to overcome class imbalance. After training and evaluating different classification models, the Decision Tree classifier produced the best overall results.

The findings indicate that the selected model can accurately classify loan applicants and help reduce financial risk. This project highlights the importance of data preprocessing, feature engineering, and model evaluation in developing accurate and reliable predictive systems for real-world financial applications.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn (SMOTE)
