# Customer Data Transformation and Cleaning Pipeline

## Project Overview

This project demonstrates a comprehensive approach to transforming, cleaning, and standardizing a customer dataset stored in CSV format. The dataset contains 50,000 entries with 25 columns, including demographic information, user behavior metrics, transaction data, and engagement scores. The main objective was to prepare the dataset for downstream analysis, reporting, or machine learning tasks by ensuring data consistency, handling missing values, correcting anomalies, and standardizing categorical and numerical features.

---

## Problem Statement

Raw customer datasets often contain issues that can hinder analysis, including:

- Missing or incomplete values across numeric and behavioral columns.
- Outliers and invalid entries (e.g., unrealistic ages, negative counts, or rates exceeding logical bounds).
- Inconsistent formatting in categorical fields such as gender, country, and signup quarter.
- Duplicate records that may bias analysis or model training.
- Inconsistent column naming conventions, making it difficult to work programmatically.

These problems can compromise the quality of insights or the performance of predictive models.

---

## Data Cleaning and Transformation Steps

The following systematic steps were performed to clean and standardize the dataset:

### 1. Extraction and Initial Inspection
- Loaded the dataset into a Pandas DataFrame.
- Conducted initial inspection to understand structure, column types, null values, and basic statistics.

### 2. Cleaning

#### 2.1 Handling Missing Values
- Numerical columns (e.g., behavioral metrics) with missing values were imputed using the median.
- Count-based columns (e.g., customer service calls, wishlist items) with missing values were replaced with zeros.
- Target and categorical fields were left intact.

#### 2.2 Correcting Outliers and Invalid Values
- Ages below 18 or above 90 were considered invalid and replaced with the median age.
- Percentage-based features (e.g., cart abandonment rate, discount usage rate, email open rate) were constrained to 0–100 and invalid entries were replaced with median values.
- Non-negative numeric columns (e.g., login frequency, total purchases, lifetime value) were clipped to ensure no negative values existed.

#### 2.3 Removing Duplicates
- Checked for duplicate rows. Since there were no complete duplicates, no deletion was required.

### 3. Standardization

#### 3.1 Column Names
- Converted all column names to lowercase, removed spaces, and standardized to `snake_case` for programmatic consistency.

#### 3.2 Categorical Values
- Standardized `gender` values to `male`, `female`, or `other`.
- Standardized `country` names (e.g., `usa`, `uk`, `canada`, etc.).
- Standardized `signup_quarter` to uppercase values (`Q1`–`Q4`).

### 4. Encoding
- Created a `gender_encoded` column for numeric representation of gender.
- Applied one-hot encoding to `country` and `signup_quarter` to prepare categorical features for machine learning models.

---

## Resulting Dataset

- Cleaned dataset contains **50,000 rows** and **34 columns** after encoding.
- All missing values have been addressed.
- All numerical columns are within logical ranges.
- Categorical columns are standardized and encoded.
- Dataset is ready for analysis, reporting, or feeding into predictive models.

---

## Tools and Libraries

- Python 3.x
- Pandas
- NumPy

---

## Conclusion

This project demonstrates a robust approach to cleaning and transforming a large customer dataset. By systematically addressing missing values, outliers, inconsistent formatting, and categorical encoding, the dataset is now structured, consistent, and ready for advanced analytics or machine learning applications. The methodology can be adapted for similar customer data pipelines in production environments.
