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

### Important Columns and Their Meanings

- **merchant:** Name of the merchant.
- **category:** Category of the transaction.
- **amt:** Transaction amount.
- **gender:** Customer gender.
- **city:** Customer's city.
- **state:** Customer's state.
- **zip:** Customer's postal code.
- **lat, long:** Customer's geographical coordinates.
- **city_pop:** Population of the customer's city.
- **job:** Customer's occupation.
- **dob:** Customer's date of birth.
- **trans_num:** Unique transaction identifier.
- **unix_time:** Transaction timestamp in Unix format.
- **merch_lat, merch_long:** Merchant's geographical coordinates.
- **is_fraud:** Indicates whether a transaction is fraudulent.
- **Date, Month, Year:** Extracted date components.
- **Hour, Minute:** Extracted time components.

## 3. Project Objectives

- Understand the structure and characteristics of a real-world dataset.
- Perform data quality assessment.
- Identify and handle missing values and duplicate records.
- Detect invalid values and statistical outliers.
- Perform univariate, bivariate, and multivariate analysis.
- Create meaningful visualizations.
- Identify patterns, trends, and relationships.
- Perform feature engineering to create useful new variables.
- Validate and export the processed dataset.

## 4. Tools and Technologies Used

- **Python:** Programming language used for analysis.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualizations.
- **Scikit-learn:** Categorical encoding.
- **Jupyter Notebook:** Interactive development environment.
- **GitHub:** Project version control and submission.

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

**Missing Values:** Identified null values and analysed their distribution across columns.

**Duplicate Records:** Checked for repeated records and evaluated whether they needed to be removed.

**Incorrect Data Types:** Examined columns with inappropriate data types and converted them where necessary.

**Inconsistent Categorical Values:** Checked categorical columns for inconsistent formatting and values.

**Invalid Records:** Examined logically invalid values, such as negative ages.

**Outlier Detection:** Used statistical techniques such as the Interquartile Range (IQR) and visualizations such as box plots to identify unusual numerical values.

**Data Cleaning:** Applied suitable techniques to handle missing values, correct data types, and address inconsistencies.

The dataset was validated again after cleaning.

### Phase 3: Exploratory Data Analysis (EDA)

EDA was performed to understand the distribution of variables and discover meaningful patterns.

#### A. Statistical Analysis

Descriptive statistics were generated to understand numerical and categorical variables.

The following measures were examined:

- Mean
- Median
- Standard deviation
- Minimum and maximum values
- Frequency counts
- Unique values

#### B. Univariate Analysis

Univariate analysis examines one variable at a time.

The following visualizations were used:

- Histograms to understand numerical distributions.
- Box plots to examine data spread and potential outliers.
- Bar charts to understand categorical distributions.

#### C. Bivariate Analysis

Bivariate analysis examines the relationship between two variables.

Scatter plots and comparison visualizations were used to study relationships between transaction amounts, age, transaction distance, and other relevant variables.

#### D. Multivariate Analysis

Multivariate analysis examines relationships among multiple variables.

Correlation heatmaps were used to identify correlations between numerical variables and understand possible patterns.

#### E. Observations

Important trends, unusual patterns, and relationships were identified from statistical results and visualizations.

At least ten meaningful observations were documented based on the actual analysis.

## 6. Important Concepts and Theory

### What is Exploratory Data Analysis?

Exploratory Data Analysis is the process of examining and understanding a dataset using statistical summaries and visualizations before applying further analytical or machine learning techniques.

It helps identify patterns, detect anomalies, understand distributions, and discover relationships between variables.

### What is Data Cleaning?

Data cleaning is the process of identifying and correcting inaccurate, incomplete, inconsistent, or duplicated data to improve data quality.

Common data-cleaning operations include:

- Handling missing values.
- Removing or addressing duplicates.
- Correcting incorrect data types.
- Standardizing inconsistent values.
- Identifying invalid records.
- Investigating outliers.

### What are Outliers?

Outliers are observations that differ significantly from the majority of the data.

They may occur because of data-entry errors, measurement issues, or genuine unusual events.

The Interquartile Range (IQR) method identifies potential outliers using:

IQR = Q3 - Q1

Lower Bound = Q1 - 1.5 × IQR

Upper Bound = Q3 + 1.5 × IQR

Values outside these boundaries are considered potential outliers. They should be investigated rather than automatically deleted.

### What is Univariate Analysis?

Univariate analysis studies a single variable to understand its distribution, frequency, central tendency, and spread.

Examples include histograms, box plots, and frequency charts.

### What is Bivariate Analysis?

Bivariate analysis examines two variables to understand whether a relationship or association exists between them.

For example, transaction amount can be compared with transaction distance using a scatter plot.

### What is Multivariate Analysis?

Multivariate analysis examines three or more variables simultaneously to understand complex relationships and patterns.

Correlation heatmaps are commonly used to visualize relationships among numerical variables.

### What is Feature Engineering?

Feature engineering is the process of creating, transforming, or selecting variables from existing data to make the dataset more useful for analysis and predictive modelling.

Examples include:

- Extracting month and hour from transaction timestamps.
- Calculating geographical distance.
- Grouping transaction amounts into categories.
- Calculating merchant-level transaction statistics.

### What is Data Leakage?

Data leakage occurs when information that would not be available at prediction time is used during model training.

For example, using the fraud label (`is_fraud`) to calculate features for predicting fraud can introduce leakage if the feature is constructed using information from the target variable.

Leakage must be avoided to ensure reliable model evaluation.

## 7. Feature Engineering

Feature engineering was performed to create meaningful new variables from existing dataset columns.

The following features were created or considered:

### Date and Time Features

- **transaction_date:** Combines year, month, and day into a single date.
- **Date:** Represents the day of the transaction.
- **Month:** Represents the month of the transaction.
- **Year:** Represents the year of the transaction.
- **Hour:** Represents the hour of the transaction.
- **Minute:** Represents the minute of the transaction.

These features help analyse transaction patterns over different time periods.

### Mathematical Features

- **age:** Represents the customer's age at the time of the transaction.
- **distance_km:** Represents the approximate geographical distance between the customer and merchant locations.

These features provide additional information about customer characteristics and transaction locations.

### Categorical Features

- **time_period:** Groups transactions into different periods of the day, if created.
- **amount_group:** Groups transaction amounts into meaningful ranges, if created.

These features simplify the analysis of transaction behaviour.

### Encoding

Categorical encoding was applied where appropriate to convert categorical values into numerical representations.

Label Encoding was used for the gender column.

### Aggregation

Merchant-level aggregation was performed to calculate:

- **merchant_avg_amount:** Average transaction amount for each merchant.
- **merchant_transaction_count:** Total number of transactions associated with each merchant.

These features help understand merchant-level transaction behaviour.

All newly created features were checked for appropriate data types and missing values. Redundant features and potential data leakage were also considered.

## 8. Project Structure

```text
EDA_Project/
│
├── Dataset/
│   └── original_dataset.csv
│
├── Output/
│   └── cleaned_dataset.csv
│
├── EDA_Analysis.ipynb
│
└── README.md
```

## 9. How to Run the Project

### Prerequisites

Install Python and Jupyter Notebook.

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Execution Steps

1. Clone or download this GitHub repository.
2. Open the project folder.
3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `EDA_Analysis.ipynb`.
5. Ensure the original CSV dataset is available in the expected folder.
6. Run the notebook cells in order.
7. The processed dataset will be saved in the Output folder.

## 10. Assumptions and Limitations

- Missing values were handled using suitable methods depending on the column.
- Potential outliers were examined before deciding how to handle them.
- Geographical distance calculated using a simplified coordinate-based method is approximate.
- Correlation indicates association and does not necessarily imply causation.
- Missing fraud labels cannot be reliably inferred from other columns and should not be treated as known fraud outcomes.
- Results depend on the quality and completeness of the original dataset.

## 11. Conclusion

This project demonstrates the application of Exploratory Data Analysis and Feature Engineering on a real-world transaction dataset.

Data cleaning improved the consistency and usability of the dataset, while statistical analysis and visualizations helped identify distributions, trends, unusual observations, and relationships among variables.

Feature engineering introduced additional information through date and time extraction, mathematical transformations, categorical grouping, encoding, and aggregation.

The final processed dataset provides a more structured foundation for further analysis and potential machine learning applications such as transaction fraud detection.

## 12. Author

- **Name:** [Your Name]
- **USN:** [Your USN]
- **Section:** [Your Section]
- **Department:** Computer Science and Engineering (Artificial Intelligence and Machine Learning)
- **College:** Sahyadri College of Engineering & Management
