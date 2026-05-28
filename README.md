# Customer Churn Prediction for a Telecom Company

## Overview

This project aims to predict customer churn for a telecom company using
machine learning techniques. Customer churn occurs when customers stop
using a company's services. By predicting churn in advance, companies
can take proactive actions to retain customers and reduce revenue loss.

## Problem Statement

Telecom companies often face high customer churn rates, which leads to
reduced revenue and increased customer acquisition costs. The objective
of this project is to analyze telecom customer data and build a
predictive model that identifies customers who are likely to churn.

## Dataset

The dataset used for this project is the **IBM Telco Customer Churn
Dataset**.

Dataset details: - Total records: 7043 - Total features: 21 - Target
variable: Churn (Yes / No)

Key features include: - Customer demographics - Contract type - Internet
services - Monthly charges - Total charges - Customer tenure

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn

## Development Environment

-   Anaconda
-   Jupyter Notebook

## Project Workflow

1.  Data Collection
2.  Data Cleaning and Preprocessing
3.  Exploratory Data Analysis (EDA)
4.  Feature Encoding
5.  Train-Test Split
6.  Machine Learning Model Training
7.  Model Evaluation
8.  Insights and Business Recommendations

## Machine Learning Model

A **Logistic Regression** model was used for predicting customer churn.

## Model Performance

-   Accuracy: \~80%
-   Precision, Recall, and F1-score were evaluated using a
    classification report.

## Key Insights

The following factors were identified as major contributors to customer
churn:

-   Contract type
-   Monthly charges
-   Customer tenure

Customers with short tenure and higher monthly charges were more likely
to churn.

## Business Recommendations

To reduce customer churn, telecom companies should:

-   Offer incentives for long-term contracts
-   Introduce loyalty programs for long-term customers
-   Provide targeted retention offers for high-risk customers
-   Improve customer support services

## Project Structure

    Customer_Churn_Prediction_Project
    │
    ├── Project_Report
    │   └── Customer_Churn_Project_Report.pdf
    │
    ├── Source_Code
    │   └── churn_prediction.ipynb
    │
    ├── Dataset
    │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
    │
    ├── Project_Screenshots
    │   ├── churn_distribution.png
    │   ├── confusion_matrix.png
    │   └── feature_importance.png
    │
    └── README.md

## Author

Siddharth

## Conclusion

This project demonstrates how machine learning can be used to predict
customer churn and help telecom companies design effective customer
retention strategies.
