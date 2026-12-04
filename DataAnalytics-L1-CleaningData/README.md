# TASK 3 – Data Cleaning

## OASIS INFOBYTE Data Analytics Internship

### Project Overview

This project focuses on cleaning a messy retail sales dataset using Python, Pandas and NumPy. The main objective is to identify and handle data quality issues and transform the raw dataset into a clean, structured and analysis-ready format.

The project demonstrates practical data cleaning techniques, including missing value handling, duplicate removal, data standardisation, outlier detection and data type correction.

## Objective

To demonstrate data cleaning skills by identifying and correcting inconsistencies in a retail sales dataset and preparing reliable data for further analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information

- **Dataset:** Retail Sales Dataset
- **Original Records:** 4,310 rows
- **Columns:** 21
- **File Format:** CSV

The dataset contains retail transaction information, including customer details, product information, order dates, quantities, sales amounts, profit, payment methods and shipping details.

## Project Workflow

### 1. Data Loading and Initial Inspection

- Loaded the retail sales dataset using Pandas.
- Examined the number of rows and columns.
- Checked column names and data types.
- Generated descriptive statistics.

### 2. Data Quality Report

- Identified missing values in each column.
- Checked duplicate records.
- Examined data types.
- Identified unusual numerical values and range anomalies.

### 3. Duplicate Removal

- Identified duplicate records using `duplicated()`.
- Removed exact duplicate rows using `drop_duplicates()`.
- Documented the number of duplicate records removed.

### 4. Missing Value Handling

- Used median imputation for numerical columns.
- Used mode imputation for categorical columns.
- Replaced unavailable customer information with an Unknown label.
- Removed records with missing essential transaction information.
- Documented the reasons for each cleaning decision.

### 5. Data Standardisation

- Removed unnecessary spaces.
- Standardised gender values.
- Normalised categorical formatting.
- Standardised return flag values.
- Converted order dates into datetime format.

### 6. Invalid Value Treatment

- Identified invalid ages.
- Checked negative quantities.
- Examined negative shipping costs and shipping days.
- Corrected invalid values using appropriate data handling techniques.

### 7. Outlier Detection

- Applied the Interquartile Range (IQR) method.
- Calculated Q1, Q3 and IQR.
- Identified lower and upper outlier boundaries.
- Used boxplots to visualise outliers.
- Retained legitimate business outliers and corrected invalid values separately.

### 8. Data Type Correction

- Converted Order ID and Customer ID into string format.
- Converted order dates into datetime format.
- Corrected numerical columns.
- Verified data types using Pandas.

### 9. Before vs After Comparison

Compared the original and cleaned datasets based on:

- Total number of rows.
- Total number of columns.
- Missing values.
- Duplicate records.
- Data type accuracy.

### 10. Dataset Export

Saved the cleaned dataset and data quality reports into CSV files.

## Repository Structure

```text
DataAnalytics-L1-CleaningData/
│
├── Data_Cleaning.ipynb
├── retail_sales_dataset.csv
├── README.md
│
└── Output/
    ├── cleaned_dataset.csv
    ├── data_quality_report.csv
    ├── outlier_report.csv
    └── initial_missing_values_report.csv
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open `Data_Cleaning.ipynb`.
5. Make sure the original dataset is in the same directory as the notebook.
6. Run the notebook cells sequentially.
7. Check the Output folder for the generated CSV files.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## Expected Outputs

| Output File | Description |
| --- | --- |
| `cleaned_dataset.csv` | Final cleaned retail sales dataset |
| `data_quality_report.csv` | Before and after data quality comparison |
| `outlier_report.csv` | Numerical outlier detection results |
| `initial_missing_values_report.csv` | Initial missing-value analysis |

## Conclusion

Through this project, I gained practical experience in identifying and handling data quality issues using Python. I applied different data cleaning techniques to improve the consistency, completeness and reliability of the retail sales dataset.

This project helped me understand the importance of data preprocessing and how raw data can be transformed into a structured and analysis-ready dataset.

## Skills Gained

- Data Cleaning and Preprocessing
- Missing Value Treatment
- Duplicate Detection
- Data Standardisation
- Outlier Detection using IQR
- Data Type Conversion
- Exploratory Data Inspection
- Python Programming
- Pandas and NumPy

---

**Internship:** OASIS INFOBYTE

**Domain:** Data Analytics

**Task:** Task 3 – Cleaning Data
