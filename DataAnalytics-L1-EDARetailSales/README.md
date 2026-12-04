# Exploratory Data Analysis on Retail Sales Data

## Oasis Infobyte Internship

| Item | Details |
|---|---|
| Track | Data Analytics |
| Level / Task | Level 1 – Task 1 |
| Project | EDA on Retail Sales Data |
| Notebook | `Retail_Sales_EDA.ipynb` |
| Dataset | `sales_data.csv` |
| Tools | Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook |

## 1. Project Overview

This project performs Exploratory Data Analysis (EDA) on an e-commerce / retail sales dataset. The analysis is intended to identify sales patterns, understand customer demographics, examine product performance, explore relationships between numerical variables, and develop practical business recommendations.

## 2. Objectives

- Inspect the dataset structure, dimensions, data types, missing values, and duplicate records.
- Calculate descriptive statistics for numerical variables.
- Examine monthly and quarterly sales trends.
- Analyze customer age groups and gender distribution.
- Identify the ten best-selling products and revenue by product category.
- Explore correlations among numerical variables.
- Create an additional visualization to investigate a business-relevant pattern.
- Summarize findings and provide actionable recommendations supported by the analysis.

## 3. Dataset Description

The project uses `sales_data.csv`, sourced from GitHub. Add the original repository or direct dataset URL below before publishing this project.

**Dataset source:** `[Add the original GitHub repository / CSV URL here]`

The dataset fields used in the analysis are expected to include:

| Column | Description |
|---|---|
| `OrderID` | Order identifier |
| `OrderDate` | Date of the order |
| `CustomerID` | Customer identifier |
| `Age` | Customer age |
| `Gender` | Customer gender |
| `Region` | Sales region |
| `Category` | Product category |
| `Product` | Product name |
| `Quantity` | Quantity purchased |
| `UnitPrice` | Unit price |
| `DiscountPct` | Discount percentage |
| `TotalAmount` | Total order / sales amount as supplied in the dataset |
| `SalesChannel` | Sales channel |
| `PaymentMethod` | Payment method |

Confirm the exact field names in the notebook. If the CSV uses different capitalization or names, update the notebook code accordingly.

## 4. Technology Stack

- **Python** – programming language
- **Pandas** – data loading, cleaning, grouping, and analysis
- **NumPy** – numerical operations
- **Matplotlib** – charts and plots
- **Seaborn** – statistical visualizations and heatmap
- **Jupyter Notebook** – interactive analysis environment

## 5. Project Workflow

1. Load the CSV dataset.
2. Inspect the dataset shape, column names, data types, null values, and duplicate records.
3. Convert the order date to a datetime data type and perform any justified preprocessing.
4. Calculate mean, median, mode, and standard deviation for numerical columns.
5. Aggregate and visualize monthly and quarterly sales.
6. Visualize customer age groups and gender distribution.
7. Calculate the top ten products by quantity sold and revenue by category.
8. Calculate correlations between numerical variables and visualize them using a heatmap.
9. Create an additional visualization, such as revenue by sales channel.
10. Write chart observations, findings, recommendations, and a conclusion.

## 6. Visualizations

Add the actual output images to the `screenshots/` folder after running the notebook.

Suggested screenshot names:

- `01_dataset_inspection.png`
- `02_descriptive_statistics.png`
- `03_monthly_sales_trend.png`
- `04_quarterly_sales_trend.png`
- `05_customer_age_distribution.png`
- `06_gender_distribution.png`
- `07_top_10_products.png`
- `08_category_revenue.png`
- `09_correlation_heatmap.png`
- `10_additional_visualization.png`

## 7. Key Findings

Complete this section after running the notebook. Record the actual values and patterns observed; do not insert assumed or sample results.

- **Sales trends:** `[Add the highest / lowest sales month or quarter and the observed pattern.]`
- **Customer demographics:** `[Add the largest age group and the gender distribution.]`
- **Product performance:** `[Add the leading products by quantity sold.]`
- **Category performance:** `[Add the highest-revenue category.]`
- **Correlation:** `[Describe the strongest meaningful relationship found in the heatmap.]`
- **Additional insight:** `[Describe the non-obvious pattern revealed by the additional chart.]`

## 8. Business Recommendations

Finalize these recommendations based on the actual notebook results.

1. **Inventory planning:** Prioritize stock replenishment for products with the highest total quantity sold, while monitoring slow-moving products to avoid overstocking.
2. **Targeted marketing:** Use the observed age-group and gender distribution to plan relevant campaigns. Validate campaign performance before reallocating marketing spend.
3. **Category strategy:** Review the highest- and lowest-revenue categories. Protect availability of strong performers and investigate pricing, assortment, and promotion opportunities for weaker categories.
4. **Sales-channel strategy:** Compare channel revenue and, where possible, order volume and average order value before deciding where to invest in promotions.
5. **Seasonal planning:** Use monthly and quarterly trends to plan inventory and campaigns ahead of recurring peaks or low-demand periods.

Keep at least three recommendations and tailor them to the results observed in the dataset.

## 9. How to Run the Project

1. Download or clone this repository.
2. Make sure `Retail_Sales_EDA.ipynb` and `sales_data.csv` are in the same project directory, or update the CSV path in the notebook.
3. Open the notebook in Jupyter Notebook / JupyterLab.
4. Select a working Python kernel.
5. Run the notebook cells from top to bottom.
6. Review the outputs and update the Key Findings and Business Recommendations sections.
7. Save the notebook and add the actual screenshots to `screenshots/`.

Install dependencies if they are not already available:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 10. Repository Structure

```text
OIBSIP/
└── DataAnalytics-L1-EDARetailSales/
    ├── README.md
    ├── Retail_Sales_EDA.ipynb
    ├── sales_data.csv
```

## 11. Conclusion

This project applies exploratory data analysis techniques to retail sales data to examine transaction patterns, customer demographics, product performance, and relationships among numerical variables. The charts and statistical summaries are used to develop evidence-based recommendations for inventory planning, customer targeting, category management, and sales-channel strategy.

The final conclusion should be updated with specific findings from the completed notebook.

---

**Internship:** Oasis Infobyte  
**Track:** Data Analytics  
**Task:** Level 1 – Task 1
