# 4SF25CI030_3A
Milestone_2/ CIE_2
# Exploratory Data Analysis (EDA) and Feature Engineering on Transaction Data

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on a real-world transaction dataset using Python.

The main objective is to understand the structure and quality of the dataset, identify patterns and relationships, handle missing and inconsistent data, visualize important trends, and create meaningful new features that can support further data analysis and machine learning tasks.

The project uses Python libraries such as Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

## 2. Dataset Information

- **Dataset Name:** [Enter dataset name]
- **Dataset Source:** [Enter original dataset website/link]
- **File Format:** CSV
- **Domain:** Financial Transactions / Fraud Detection
- **Original Rows:** [Enter original row count]
- **Original Columns:** [Enter original column count]

### Dataset Description

The dataset contains transaction-related information, including transaction amounts, merchant details, customer information, geographical coordinates, transaction dates, and fraud indicators.

It can be used to explore transaction behaviour, identify unusual transaction patterns, and understand factors associated with potentially fraudulent transactions.

### Important Columns

| Column | Description |
|---|---|
| merchant | Name of the merchant |
| category | Category of the transaction |
| amt | Transaction amount |
| gender | Customer gender |
| city | Customer's city |
| state | Customer's state |
| zip | Customer's postal code |
| lat, long | Customer's geographical coordinates |
| city_pop | Population of the customer's city |
| job | Customer's occupation |
| dob | Customer's date of birth |
| trans_num | Unique transaction identifier |
| unix_time | Transaction timestamp in Unix format |
| merch_lat, merch_long | Merchant's geographical coordinates |
| is_fraud | Indicates whether a transaction is fraudulent |
| Date, Month, Year | Extracted date components |
| Hour, Minute | Extracted time components |

## 3. Project Objectives

- Understand the structure and characteristics of a real-world dataset.
- Perform data quality assessment.
- Identify and handle missing values and duplicate records.
- Detect invalid values and statistical outliers.
- Perform univariate, bivariate, and multivariate analysis.
- Create meaningful visualizations.
- Identify patterns, trends, and relationships.
- Perform feature engineering to improve the dataset.
- Validate and export the processed dataset.

## 4. Tools and Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualizations |
| Scikit-learn | Categorical encoding |
| Jupyter Notebook | Interactive development environment |
| GitHub | Project version control and submission |

## 5. Methodology

### Phase 1: Data Loading and Understanding

The original CSV dataset was loaded using Pandas.

The following operations were performed:
- Displayed the first and last records.
- Checked the total number of rows and columns.
- Examined column names and data types.
- Calculated dataset memory usage.
- Understood the meaning of important columns.

### Phase 2: Data Quality Assessment and Cleaning

Data quality assessment was performed to identify problems that could affect the analysis.

The following checks were carried out:

**Missing Values:** Identified null values and analysed their distribution across columns.

**Duplicate Records:** Checked for repeated records and evaluated whether they needed to be removed.

**Incorrect Data Types:** Examined columns with inappropriate data types and converted them where necessary.

**Inconsistent Categorical Values:** Checked categorical columns for inconsistent formatting and values.

**Invalid Records:** Examined values such as negative ages and other logically invalid
