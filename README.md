Employee Data Analysis – IBM HR Analytics
Project Overview

This project focuses on analyzing employee data using Python and Pandas.

The main objective is to understand employee attrition and identify factors that may influence employees to leave an organization.

Dataset
Dataset Name: IBM HR Analytics Employee Attrition
Source: Kaggle
Format: CSV
Rows: 1470
Columns: 35
Tools and Technologies
Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook
Git and GitHub
Project Structure
text
Employee-Data-Analysis/
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── notebooks/
│   └── employee_analysis.ipynb
├── README.md
└── .gitignore

Initial Data Analysis

The following operations were performed:

Loaded the CSV dataset using Pandas.
Checked the dataset shape using df.shape.
Examined column information using df.info().
Generated descriptive statistics using df.describe().
Checked missing values using df.isna().sum().
Checked duplicate records using df.duplicated().sum().
Business Questions
Which department has the highest employee attrition?
Does employee age influence attrition?
Does monthly income affect employee attrition?
Does job satisfaction influence employee attrition?
Does overtime affect employee attrition?
Current Project Status
Dataset selected and loaded.
Initial data summary completed.
Business questions identified.
Git feature branch created.
Author

Add your name here.