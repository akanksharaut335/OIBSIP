# House Price Prediction Using Linear Regression

**OASIS INFOBYTE \| Data Analytics Internship**\
**Level 2 -- Task 1**

## Project Information

  Detail              Description
  ------------------- ------------------------
  Project Name        House Price Prediction
  Intern              Akanksha Raut
  Organization        Oasis Infobyte
  Internship Domain   Data Analytics
  Task                Level 2 -- Task 1
  Dataset             Ames Housing Dataset
  Target Variable     `SalePrice`

## Project Overview

This project focuses on predicting house sale prices using machine
learning. The Ames Housing dataset contains information about
residential properties, such as living area, overall quality, number of
bedrooms, garage capacity and neighborhood.

The project uses Python and Linear Regression to study how these
features relate to house prices and to make predictions based on the
available data.

## Objectives

-   Understand and explore the housing dataset.
-   Identify and handle missing values.
-   Select useful features for price prediction.
-   Visualize relationships between house features and sale prices.
-   Build a Linear Regression model.
-   Evaluate model performance using standard regression metrics.
-   Compare Linear Regression with Ridge Regression.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Scikit-learn

## Dataset

The project uses the **Ames Housing dataset**. The target column is
`SalePrice`, which represents the sale price of each house.

Some of the features used in the model include:

-   `Lot Area` -- Lot size
-   `Gr Liv Area` -- Above-ground living area
-   `Overall Qual` -- Overall material and finish quality
-   `Total Bsmt SF` -- Total basement area
-   `Garage Cars` -- Garage capacity
-   `Full Bath` -- Number of full bathrooms
-   `Bedroom AbvGr` -- Bedrooms above ground
-   `House Age` -- Property age at the time of sale
-   `Neighborhood` -- Location of the property

## Project Workflow

1.  **Load the dataset:** Read the CSV file using Pandas.
2.  **Understand the data:** Check dataset dimensions, data types,
    summary statistics and missing values.
3.  **Clean the data:** Handle missing values and check for duplicate
    records.
4.  **Explore the data:** Use charts to examine sale prices and
    relationships between selected features.
5.  **Prepare features:** Select relevant numerical and categorical
    columns and create the `House Age` feature.
6.  **Preprocess the data:** Impute missing values and encode the
    neighborhood column.
7.  **Split the data:** Divide the dataset into training and testing
    sets using an 80:20 split.
8.  **Train the model:** Fit a Linear Regression model on the training
    data.
9.  **Evaluate the model:** Calculate MSE, RMSE and R² score.
10. **Review predictions:** Compare actual and predicted house prices
    and inspect residuals.
11. **Compare models:** Train a Ridge Regression model and compare its
    performance with Linear Regression.

## Model Evaluation

The models are evaluated using the following metrics:

  -----------------------------------------------------------------------
  Metric                              Meaning
  ----------------------------------- -----------------------------------
  Mean Squared Error (MSE)            Average squared difference between
                                      actual and predicted prices

  Root Mean Squared Error (RMSE)      Square root of MSE; expressed in
                                      the target variable's units

  R² Score                            Indicates how much variation in
                                      house prices is explained by the
                                      model
  -----------------------------------------------------------------------

The actual metric values are available in the notebook output and the
generated model comparison file.

## Project Structure

``` text
DataAnalytics-L2-Task1-HousePricePrediction/
│
├── House_Price_Prediction.ipynb
├── House price dataset.csv
│
└── Output/
    ├── coefficient_analysis.csv
    ├── house_price_model.pkl
    ├── house_price_predictions.csv
    └── model_comparison.csv
└── README.md
```

*Note: Output files and the saved model will appear after running the
notebook cells that generate them. Include the dataset in the repository
only if its sharing or redistribution terms allow it.*

## How to Run the Project

1.  Clone the OIBSIP repository:

    ``` bash
    git clone https://github.com/YOUR_USERNAME/OIBSIP.git
    ```

2.  Open the project folder:

    ``` bash
    cd OIBSIP/DataAnalytics-L2-Task1-HousePricePrediction
    ```

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
    ```

4.  Open Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

5.  Open `House_Price_Prediction.ipynb` and run the cells in order.

Make sure the dataset file is in the same folder as the notebook, or
update the dataset path in the loading cell.

## Key Learning Outcomes

-   Practiced data inspection and cleaning using Pandas.
-   Explored numerical and categorical housing features.
-   Learned how to prepare data for a machine learning model.
-   Applied Linear Regression for a regression problem.
-   Evaluated predictions using MSE, RMSE and R².
-   Compared Linear Regression and Ridge Regression.

## Conclusion

This project demonstrates a basic end-to-end machine learning workflow
for house price prediction. It covers data exploration, preprocessing,
model training, prediction and evaluation. The notebook also compares
Linear Regression with Ridge Regression to understand how a regularized
model performs on the selected housing features.

The model's performance should be interpreted using the evaluation
results produced when the notebook is run.

------------------------------------------------------------------------

**Oasis Infobyte -- Data Analytics Internship**\
**Level 2 \| Task 1 -- House Price Prediction**

#OasisInfobyte #OIBSIP #DataAnalytics #Python #MachineLearning
#LinearRegression #HousePricePrediction
