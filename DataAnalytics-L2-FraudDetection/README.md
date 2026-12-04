# TASK 3 – Fraud Detection

## OASIS INFOBYTE Data Analytics Internship

### Project Overview

This project focuses on identifying fraudulent credit card transactions using machine learning. The main challenge is the highly imbalanced nature of the dataset, where fraudulent transactions make up only a very small percentage of all transactions.

The project uses Python, Pandas, Scikit-learn and SMOTE to prepare the data, train classification models and evaluate their ability to detect fraud.

## Objective

Build a machine learning pipeline that can distinguish fraudulent transactions from genuine transactions while addressing class imbalance.

## Dataset

**Dataset name:** Credit Card Fraud Detection  
**Source:** Kaggle – Machine Learning Group / ULB  
**Dataset link:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud  
**File name:** `creditcard.csv`

The benchmark dataset contains:

- Total transactions: 284,807
- Genuine transactions: 284,315
- Fraudulent transactions: 492
- Total columns: 31
- Fraud percentage: approximately 0.1727%

The target column is `Class`:
- `0` represents a genuine transaction.
- `1` represents a fraudulent transaction.

The features `V1` to `V28` are anonymised PCA-transformed variables. The dataset also contains `Time` and `Amount`.

Download the dataset from Kaggle and place `creditcard.csv` in the project folder. The dataset file is not included in this repository.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)

## Project Workflow

1. Loaded the credit card transaction dataset and inspected its structure.
2. Checked missing values and duplicate records.
3. Analysed the distribution of genuine and fraudulent transactions.
4. Explored transaction amounts for both classes.
5. Analysed transaction activity by hour using the `Time` column.
6. Explained why accuracy alone can be misleading for an imbalanced dataset.
7. Separated the input features and target variable.
8. Split the data into training and testing sets using stratification.
9. Scaled the features using `StandardScaler`.
10. Applied SMOTE to the training data to address class imbalance.
11. Trained Logistic Regression and Random Forest classifiers.
12. Evaluated both models using precision, recall, F1-score, confusion matrices and ROC-AUC.
13. Compared model performance and examined feature importance and Logistic Regression coefficients.
14. Discussed how the system could be scaled for high-volume transaction processing.

## Models Used

### 1. Logistic Regression

Logistic Regression was used as a baseline classification model for predicting whether a transaction is genuine or fraudulent.

### 2. Random Forest

Random Forest was used as an ensemble classification model. It combines multiple decision trees to make predictions.

## Handling Class Imbalance

The dataset is highly imbalanced, with only approximately 0.1727% fraudulent transactions.

SMOTE (Synthetic Minority Oversampling Technique) was applied only to the training data. It creates synthetic minority-class examples using existing minority observations and their nearest neighbours.

The test data was not resampled, so evaluation was performed on the original class distribution.

## Model Evaluation

The models were evaluated using:

- **Precision:** How many transactions predicted as fraud were actually fraudulent.
- **Recall:** How many actual fraudulent transactions were correctly detected.
- **F1-score:** The harmonic mean of precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between the two classes across different thresholds.
- **Accuracy:** Also reported, but not considered sufficient on its own for this imbalanced dataset.

### Results

The following values are from the executed notebook:

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9741 | 0.0578 | 0.9184 | 0.1088 | 0.9708 |
| Random Forest | 0.9976 | 0.4038 | 0.8571 | 0.5490 | 0.9827 |

Random Forest achieved the higher F1-score and ROC-AUC in this run. Logistic Regression achieved higher recall. This shows the trade-off between detecting more fraud cases and reducing false fraud alerts.

Recall is especially important in fraud detection because missed fraudulent transactions can lead to financial losses. Precision also matters because too many false alerts can inconvenience genuine customers and increase investigation work.

## Feature Analysis

Feature analysis was performed using:

- Random Forest feature importance.
- Logistic Regression coefficients.

The dataset's `V1` to `V28` features are anonymised PCA components, so their original real-world meanings cannot be directly identified from the dataset.

## Scalability

For a system processing around one million transactions per hour, possible improvements include:

- Using Apache Kafka to receive and stream transaction events.
- Using distributed processing tools such as Apache Spark where required.
- Deploying the trained model as a low-latency prediction service.
- Scaling application instances based on transaction volume.
- Monitoring prediction latency, throughput, false alerts and model performance.
- Retraining the model when transaction patterns change.

These are proposed production improvements; they are not implemented as part of this notebook.

## How to Run the Project

1. Clone or download this project folder.
2. Download `creditcard.csv` from the Kaggle dataset link above.
3. Place `creditcard.csv` in the same folder as the notebook.
4. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
```

5. Open Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Fraud_Detection.ipynb` and run the cells in order.

## Project Structure

```text
TASK_3_FRAUD_DETECTION/
│
├── Fraud_Detection.ipynb
├── outputs/
│   ├── class_distribution.png
│   ├── class_percentage.png
│   ├── transaction_amount.png
│   ├── time_analysis.png
│   ├── fraud_by_hour.png
│   ├── smote_comparison.png
│   ├── model_comparison.png
│   ├── lr_confusion_matrix.png
│   ├── rf_confusion_matrix.png
│   ├── roc_curve.png
│   ├── feature_importance.png
│   └── logistic_coefficients.png
│
└── README.md
```

The `outputs` folder contains plots saved by the notebook. Make sure the folder exists before running the notebook.

## Conclusion

In this project, I explored a highly imbalanced credit card transaction dataset and developed two machine learning classification models to detect fraudulent transactions.

I used SMOTE to address class imbalance in the training data and evaluated Logistic Regression and Random Forest using multiple classification metrics. The comparison showed that Random Forest achieved a higher F1-score and ROC-AUC in this experiment, while Logistic Regression achieved higher recall.

This project helped me understand the challenges of imbalanced classification, the importance of choosing suitable evaluation metrics and the role of machine learning in detecting potentially fraudulent financial transactions.

---

**Internship:** OASIS INFOBYTE – Data Analytics  
**Task:** Task 3 – Fraud Detection
