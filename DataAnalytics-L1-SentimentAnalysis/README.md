# Task 4 -- Sentiment Analysis

**OASIS INFOBYTE \| Data Analytics Internship**

## Project Overview

This project focuses on performing sentiment analysis on Twitter data
using Natural Language Processing (NLP) and machine learning. The aim is
to classify tweets into three sentiment categories: **Positive, Negative
and Neutral**.

The project uses text preprocessing and TF-IDF vectorization to prepare
tweet data, followed by training and evaluating two machine learning
models.

## Objectives

-   Explore and clean the Twitter dataset.
-   Preprocess tweet text for sentiment classification.
-   Visualize sentiment distribution and frequently used words.
-   Convert text into numerical features using TF-IDF.
-   Train and compare Naive Bayes and Logistic Regression models.
-   Evaluate model performance using standard classification metrics.
-   Examine misclassified tweets and test custom examples.
-   Perform an additional evaluation using a separate validation
    dataset.

## Tools and Technologies

-   Python
-   Jupyter Notebook
-   Pandas and NumPy
-   Matplotlib and Seaborn
-   NLTK
-   WordCloud
-   Scikit-learn

## Dataset

The project uses the Twitter Entity Sentiment Analysis dataset,
containing tweet text and sentiment labels.

Two CSV files are included:

-   `twitter_training.csv` -- Main dataset used for data exploration and
    the 80:20 stratified train-test split.
-   `twitter_validation.csv` -- Separate dataset used for additional
    validation after model training.

Only **Positive, Negative and Neutral** records are used in the main
analysis. The `Irrelevant` category is excluded.

## Project Workflow

1.  **Data loading and exploration:** Load the CSV file and inspect its
    structure, missing values, duplicates and sentiment categories.
2.  **Data cleaning:** Remove records with missing text or sentiment,
    exclude irrelevant labels and remove duplicate records.
3.  **Text preprocessing:** Convert text to lowercase, remove URLs,
    mentions, punctuation and unnecessary characters, tokenize words,
    remove stopwords and apply lemmatization. Important negation words
    are retained.
4.  **Visualization:** Create a sentiment distribution chart and
    WordClouds for the three sentiment categories.
5.  **Feature extraction:** Apply TF-IDF to convert cleaned tweets into
    numerical features.
6.  **Model training:** Split the main dataset into 80% training and 20%
    testing data, then train Multinomial Naive Bayes and Logistic
    Regression.
7.  **Model evaluation:** Compare accuracy, precision, recall and
    F1-score, and review confusion matrices.
8.  **Error analysis:** Inspect five misclassified tweets and consider
    possible reasons for incorrect predictions.
9.  **Prediction:** Test the selected model with custom tweets.
10. **Additional validation:** Evaluate the selected model using
    `twitter_validation.csv` without fitting a new TF-IDF vectorizer.

## Machine Learning Models

  -----------------------------------------------------------------------
  Model                               Purpose
  ----------------------------------- -----------------------------------
  Multinomial Naive Bayes             Classifies tweets using
                                      word-feature probabilities.

  Logistic Regression                 Predicts sentiment categories using
                                      TF-IDF features.
  -----------------------------------------------------------------------

The models are compared using:

-   Accuracy
-   Precision
-   Recall
-   F1-score
-   Confusion matrix

The model with the better weighted F1-score on the test set is selected
for the additional prediction and validation steps. Actual scores are
available in the executed notebook.

## Project Structure

``` text
DataAnalytics-L1-SentimentAnalysis/
│
├── Sentiment_Analysis.ipynb
├── twitter_training.csv
├── twitter_validation.csv
├── sentiment_wordcloud.png
│
├── outputs/
│   ├── sentiment_distribution.png
│   ├── naive_bayes_confusion_matrix.png
│   ├── logistic_regression_confusion_matrix.png
│   └── model_comparison.png
│
└── README.md
```

## How to Run the Project

1.  Clone or download the `OIBSIP` repository.
2.  Open the `DataAnalytics-Task4-SentimentAnalysis` folder.
3.  Make sure both CSV files are in the same folder as the notebook.
4.  Open `Sentiment_Analysis.ipynb` in Jupyter Notebook.
5.  Run the notebook cells in order, starting from the first cell.
6.  The notebook installs/imports the required libraries, processes the
    data, trains the models and generates the visualizations.

If required, install the dependencies manually:

``` bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud
```

## Output Files

The notebook generates the following visualizations:

-   `sentiment_wordcloud.png` -- WordClouds for Positive, Negative and
    Neutral tweets.
-   `outputs/sentiment_distribution.png` -- Sentiment category
    distribution.
-   `outputs/naive_bayes_confusion_matrix.png` -- Naive Bayes confusion
    matrix.
-   `outputs/logistic_regression_confusion_matrix.png` -- Logistic
    Regression confusion matrix.
-   `outputs/model_comparison.png` -- Comparison of model evaluation
    metrics.

## Conclusion

This project demonstrates how NLP and machine learning can be used to
classify social media text into Positive, Negative and Neutral
sentiments. The tweets are cleaned and transformed using TF-IDF, and two
machine learning models are trained and compared using standard
evaluation metrics.

The project provided practical experience in data cleaning, text
preprocessing, feature extraction, model evaluation, visualization and
sentiment prediction. The results also show how sentiment analysis can
support customer feedback analysis, product review monitoring and
understanding public opinion.

------------------------------------------------------------------------

**Internship:** OASIS INFOBYTE -- Data Analytics\
**Task:** Task 4 -- Sentiment Analysis
