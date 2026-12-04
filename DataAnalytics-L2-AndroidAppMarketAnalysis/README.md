# TASK 4 -- Unveiling the Android App Market (Google Play Store Analysis)

## OASIS INFOBYTE Data Analytics Internship

### Project Overview

This project focuses on analysing the Google Play Store ecosystem using
Python. The main aim is to understand app categories, ratings, app
sizes, installs, pricing patterns and user feedback through exploratory
data analysis and sentiment analysis.

The project uses two datasets: Google Play Store app details and Google
Play Store user reviews. The data is cleaned and analysed using Pandas,
NumPy, Matplotlib, Seaborn, Plotly and TextBlob.

## Objectives

-   Clean and prepare the Google Play Store apps and user reviews
    datasets.
-   Explore the distribution of apps across different categories.
-   Analyse app ratings and average ratings by category.
-   Study the relationship between app size and number of installs.
-   Compare free and paid applications and explore paid app prices.
-   Calculate an illustrative revenue estimate by category.
-   Classify user reviews as positive, negative or neutral.
-   Compare review sentiment across app categories.
-   Present findings that may help developers understand the app market.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Plotly
-   TextBlob

## Dataset

The project uses the following CSV files:

1.  `googleplaystore.csv` -- Contains app information such as app name,
    category, rating, reviews, size, installs, type, price and content
    rating.
2.  `googleplaystore_user_reviews.csv` -- Contains user review text and
    sentiment-related fields.

### Dataset Source

Kaggle -- Google Play Store Apps\
https://www.kaggle.com/datasets/lava18/google-play-store-apps

Download the dataset and place both CSV files in the same folder as the
Jupyter Notebook.

## Project Structure

``` text
TASK_4_ANDROID_APP_MARKET_ANALYSIS/
│
├── Android_App_Market_Analysis.ipynb
├── googleplaystore.csv
├── googleplaystore_user_reviews.csv
├── outputs/
│   ├── category_distribution.png
│   ├── ratings_distribution.png
│   ├── average_rating_category.png
│   ├── app_size_installs.png
│   ├── free_paid_distribution.png
│   └── sentiment_analysis.png
└── README.md
```

The `outputs` folder is created by the notebook if it does not already
exist. Some charts are displayed interactively or within the notebook
and may not be saved as separate image files.

## Installation

Install the required libraries in a Jupyter Notebook cell:

``` python
%pip install pandas numpy matplotlib seaborn plotly textblob
```

If a package is already installed, it does not need to be installed
again.

## How to Run the Project

1.  Download the two CSV files from Kaggle.
2.  Keep both CSV files in the project folder.
3.  Open `Android_App_Market_Analysis.ipynb` using Jupyter Notebook.
4.  Run the notebook cells in order, starting from the import and
    dataset-loading cells.
5.  Check the data-cleaning results and visualisations.
6.  Review the printed findings and final conclusion.

## Analysis Performed

### 1. Data Loading and Cleaning

-   Loaded the apps dataset and reviews dataset separately.
-   Checked dataset shape, data types and missing values.
-   Removed duplicate records.
-   Converted installs, price, ratings and review counts into numeric
    formats.
-   Converted app sizes from MB and KB into MB.
-   Handled missing values and removed invalid records.
-   Removed blank user reviews.

### 2. Category Analysis

-   Counted applications in each category.
-   Created a bar chart to compare category sizes.
-   Identified categories with the largest number of listed apps.

### 3. Ratings Analysis

-   Examined the distribution of app ratings.
-   Calculated the average rating for each category.
-   Compared categories with higher and lower average ratings.

### 4. App Size and Installs

-   Created a scatter plot of app size against installs.
-   Calculated the correlation between app size and installs.
-   Used the correlation result to describe the strength and direction
    of the linear relationship.

### 5. Pricing Analysis

-   Compared free and paid applications.
-   Explored the price distribution of paid apps.
-   Identified some of the highest-priced apps.
-   Calculated an illustrative revenue estimate by category.

**Revenue estimate limitation:** The calculation of installs multiplied
by listed price is only a rough theoretical estimate. Installs are not
necessarily paid purchases, and the dataset does not contain actual
transaction or revenue information. Therefore, this result should not be
treated as actual developer earnings.

### 6. Sentiment Analysis

-   Used TextBlob to calculate review polarity.
-   Classified reviews as positive, negative or neutral.
-   Compared the overall distribution of review sentiment.
-   Merged review data with app categories to compare average sentiment
    across categories.

TextBlob provides a basic sentiment approach. It may not correctly
interpret sarcasm, slang, mixed opinions or context-dependent language.

### 7. Interactive Visualisation

Plotly was used to create interactive charts for app category
distribution, average category ratings and paid app price distribution.

## Key Questions Explored

-   Which app categories contain the largest number of applications?
-   How are app ratings distributed?
-   Which categories have higher average ratings?
-   Is app size related to the number of installs?
-   Are most applications free or paid?
-   How do paid app prices vary?
-   Which categories have higher estimated revenue proxies?
-   What is the overall sentiment of user reviews?
-   Which categories have more positive or negative review sentiment?

## Conclusion

This project uses exploratory data analysis and sentiment analysis to
study different aspects of the Google Play Store. It covers app category
competition, ratings, app size, installs, pricing and user feedback.

The analysis can help a developer:

1.  **Understand competition:** App counts can help identify categories
    with many existing applications. Developers should also investigate
    user demand and competing apps before choosing a category.
2.  **Focus on app quality:** Category ratings provide a useful overview
    of user feedback. Developers should study reviews to identify
    features and issues that affect user satisfaction.
3.  **Use customer feedback:** Sentiment analysis can help highlight
    positive and negative opinions. Reviewing common complaints and
    suggestions may help improve an app before and after launch.

The results describe patterns in the available dataset and should be
considered alongside current market research before making business
decisions.

## Author

**Akanksha Raut**

Data Analytics Internship -- OASIS INFOBYTE

------------------------------------------------------------------------

*This project was completed for learning and practical data analysis
purposes.*
