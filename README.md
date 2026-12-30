ML Week 02 – Telco Customer Churn Prediction

Project Overview

This project focuses on preparing and preprocessing the Telco Customer Churn dataset using Python and Machine Learning techniques.

The main objective is to understand customer data, handle missing values, convert categorical variables into numerical format, and prepare the dataset for building a Machine Learning model.

Dataset Description

Dataset Name: WA_Fn-UseC_-Telco-Customer-Churn.csv

The dataset contains customer information from a telecommunications company.

Total Records: 7,043
Total Columns: 21
Target Variable: Churn
Selected Features

The following features are used for the analysis:

Tenure
Monthly Charges
Total Charges
Contract
Internet Service
Target Variable:

Churn (Yes / No)
Technologies Used

Python
Jupyter Notebook
NumPy
Pandas
Scikit-learn
Implementation Steps

Import Libraries
Imported the required Python libraries, including NumPy, Pandas, and Scikit-learn.

Load Dataset
Loaded the Telco Customer Churn dataset using Pandas.

Feature Selection
Selected the relevant columns required for customer churn analysis.

Data Conversion
Converted the TotalCharges column into a numeric data type.

Handling Missing Values
Identified invalid or missing values in TotalCharges and replaced them using the median value.

Encoding Categorical Variables
Used One-Hot Encoding with pd.get_dummies() to convert categorical features into numerical format.

Target Variable Encoding
Converted the Churn column into numerical values:

Yes = 1
No = 0
Train-Test Splitting
Split the dataset into training and testing sets using train_test_split().

Training Data: 80%
Testing Data: 20%
Random State: 42
Project Files

ML-Week-02/ │ ├── ML Week - 02.ipynb ├── WA_Fn-UseC_-Telco-Customer-Churn.csv └── README.md

Objective

To understand the basic Machine Learning workflow, perform data preprocessing, handle missing values, encode categorical variables, and prepare data for customer churn prediction.

Conclusion

In this week, the Telco Customer Churn dataset was successfully loaded and preprocessed. The selected features were converted into a suitable format, and the dataset was split into training and testing sets.

This preprocessing work provides the foundation for developing a Logistic Regression model in the next stage.
