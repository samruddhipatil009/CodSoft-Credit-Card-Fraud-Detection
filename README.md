# Credit Card Fraud Detection

## Overview

This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The goal is to classify transactions as either genuine or fraudulent based on transaction features.

## Objective

To build a predictive model that can identify fraudulent credit card transactions and help reduce financial losses caused by fraud.

## Dataset

The project uses the **Credit Card Fraud Detection Dataset**, which contains anonymized transaction data along with a target variable (`Class`).

* **Class = 0:** Genuine Transaction
* **Class = 1:** Fraudulent Transaction

**Note:** The dataset has not been included in this repository due to its large file size.

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Methodology

1. Loaded and explored the dataset.
2. Checked for missing values.
3. Analyzed class distribution.
4. Handled class imbalance using undersampling.
5. Split the dataset into training and testing sets.
6. Applied feature scaling using StandardScaler.
7. Trained a Logistic Regression model.
8. Evaluated the model using accuracy score, classification report, and confusion matrix.

## Repository Contents

* `fraud_detection.ipynb` – Jupyter Notebook containing the complete implementation.
* `Credit_Card_Fraud_Detection_Report.pdf` – Project report with screenshots and conclusions.
* `README.md` – Project documentation.

## Conclusion

The Logistic Regression model successfully classified credit card transactions into fraudulent and genuine categories. This project demonstrates the practical application of machine learning techniques in fraud detection.

## Author

**Samruddhi Patil**
