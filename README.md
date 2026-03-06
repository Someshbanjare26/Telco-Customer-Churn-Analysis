Customer Churn Analysis
Project Overview

Customer churn is one of the most important challenges for telecom companies. Understanding why customers leave a service can help organizations improve customer retention strategies and enhance service quality.

This project performs an Exploratory Data Analysis (EDA) on a telecom customer dataset to identify key factors that influence customer churn. Using Python-based data analysis and visualization techniques, the project uncovers patterns related to customer demographics, contract types, service usage, and payment methods.

Objectives

Analyze customer behavior and identify patterns associated with churn

Understand how different services influence customer retention

Identify high-risk customer segments

Generate insights that can help improve customer retention strategies

Dataset

The dataset contains information about telecom customers including:

Customer demographic information

Account details

Services subscribed by customers

Payment methods

Contract types

Customer churn status

Key features in the dataset include:

Gender

SeniorCitizen

Tenure

Contract Type

Internet Service

Phone Service

Online Security

Online Backup

Device Protection

Tech Support

Streaming TV

Streaming Movies

Payment Method

Monthly Charges

Total Charges

Churn

Tools and Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Data Preprocessing

Several preprocessing steps were performed before analysis:

Handling missing values in the TotalCharges column

Converting TotalCharges to numeric format

Transforming categorical variables for better visualization

Converting binary variables such as SeniorCitizen into readable categories

Checking dataset structure and distributions

Exploratory Data Analysis

The analysis focuses on understanding how different variables affect customer churn.

Overall Churn Distribution

The dataset shows that approximately 26.5% of customers have churned, while the majority remain active.

Churn by Demographic Factors

Gender does not show a significant difference in churn behavior. However, senior citizens show a relatively higher churn rate compared to non-senior customers.

Churn by Customer Tenure

Customers with shorter tenure have a higher likelihood of churn, while customers who stay longer with the company tend to remain loyal.

Churn by Contract Type

Customers with month-to-month contracts show the highest churn rate, whereas customers with one-year and two-year contracts are significantly more stable.

Churn by Internet Service

Customers using fiber optic internet service exhibit higher churn rates compared to DSL users and customers without internet services.

Churn by Additional Services

Customers who do not subscribe to services such as OnlineSecurity, TechSupport, DeviceProtection, and OnlineBackup tend to churn more frequently.

Churn by Payment Method

Customers using Electronic Check payment methods show a higher churn tendency compared to other payment methods.

Key Insights

Approximately 26.5% of customers have churned

Short-tenure customers are more likely to leave the service

Month-to-month contracts have the highest churn rate

Lack of additional support services increases churn probability

Fiber optic internet users show higher churn behavior

Electronic check payment users have higher churn rates

Project Structure
Customer-Churn-Analysis
│
├── data
│   └── telecom_churn_dataset.csv
│
├── notebook
│   └── churn_analysis.ipynb
│
├── images
│   └── churn_visualizations.png
│
├── report
│   └── churn_analysis_report.pdf
│
└── README.md
Results

The analysis highlights important factors affecting customer churn. These insights can help organizations improve retention strategies by focusing on customer support services, contract types, and early customer engagement.

Future Work

Future improvements to this project may include:

Building a machine learning model to predict churn

Feature importance analysis

Customer segmentation

Deployment of a churn prediction dashboard

Author

Somesh Banjare
