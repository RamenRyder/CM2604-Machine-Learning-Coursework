# CM2604 Machine Learning Coursework

## Telco Customer Churn Prediction

This repository contains the implementation of a machine learning project that predicts customer churn using the Telco Customer Churn dataset.

The project explores customer data, applies preprocessing techniques, implements three classification algorithms, and evaluates their performance to identify a suitable model for predicting customer churn.

**Dataset source:** [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Project Objectives

- Perform exploratory data analysis (EDA).
- Prepare and preprocess the dataset.
- Implement K-Nearest Neighbours (KNN).
- Implement Logistic Regression.
- Implement Random Forest.
- Tune model hyperparameters using GridSearchCV.
- Evaluate and compare model performance using accuracy, precision, recall, F1-score, and ROC-AUC.

## Dataset

The project uses the Telco Customer Churn dataset, which contains 7,043 customer records and information about their demographics, subscribed services, account details, and churn status.

The dataset can be downloaded from the Kaggle link above.

**Note:** The dataset CSV file is not included in this repository. Download it from Kaggle and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the same directory as the Jupyter Notebook before running the code.

## Implementation

The project was implemented using Python in a Jupyter Notebook.

The following libraries are used:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Running the Project

1. Clone or download this repository.
2. Download the dataset from the Kaggle link provided above.
3. Place the CSV file in the same directory as the Jupyter Notebook.
4. Open `Telco_Customer_Churn_Prediction.ipynb` in Jupyter Notebook or Google Colab.
5. Run the notebook cells in order.

## Models Evaluated

- K-Nearest Neighbours (KNN)
- Logistic Regression
- Random Forest

The models are evaluated and compared using the test dataset to assess their ability to predict customer churn.
