# TASK 2 – Customer Segmentation Analysis

## OASIS INFOBYTE Data Analytics Internship

### Project Overview

This project focuses on Customer Segmentation Analysis using the Online Retail dataset. The main objective is to group customers based on their purchasing behaviour using the K-Means clustering algorithm.

RFM (Recency, Frequency, and Monetary) analysis is used to understand customer purchase patterns and identify different customer segments. These segments can help businesses develop targeted marketing strategies and improve customer relationships.

### Objectives

- Analyse customer purchasing behaviour.
- Clean and prepare the retail dataset.
- Perform RFM analysis.
- Apply K-Means clustering to segment customers.
- Determine the optimal number of clusters using the Elbow Method.
- Visualise and interpret customer segments.
- Suggest marketing strategies for different customer groups.

### Dataset

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Link:** https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains online retail transactions from a UK-based online store.

**Dataset Features:**
- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Project Workflow

**1. Data Loading and Inspection**
- Loaded the Online Retail dataset.
- Checked dataset structure and column information.
- Identified missing values and duplicate records.

**2. Data Cleaning**
- Removed duplicate records.
- Handled missing CustomerID values.
- Removed cancelled transactions.
- Removed invalid quantities and prices.

**3. Exploratory Data Analysis**
- Calculated total sales and number of customers.
- Analysed average purchase value and purchase frequency.
- Calculated historical customer spending.

**4. RFM Analysis**

Created three behavioural features:

- Recency: Number of days since the customer's last purchase.
- Frequency: Number of unique purchases made by the customer.
- Monetary: Total amount spent by the customer.

**5. Data Standardisation**
- Applied StandardScaler to normalise the RFM features before clustering.

**6. K-Means Clustering**
- Used the Elbow Method to identify a suitable number of clusters.
- Applied K-Means clustering.
- Evaluated clustering using the Silhouette Score.

**7. Data Visualisation**
- RFM distribution plots.
- Elbow Method graph.
- Customer cluster scatter plots.
- Customer distribution bar chart.
- Cluster profile heatmap.

**8. Customer Profiling**
- Calculated average RFM values for each cluster.
- Identified different customer purchasing patterns.
- Suggested marketing strategies for each segment.

### Customer Segments

The analysis identifies customer groups based on their purchasing behaviour,