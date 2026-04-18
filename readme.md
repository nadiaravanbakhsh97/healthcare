# Stroke Prediction using Machine Learning

## Overview

This project focuses on predicting the likelihood of stroke using machine learning techniques on a real-world healthcare dataset.
The goal is to build models that can effectively identify high-risk patients, with special attention to handling imbalanced medical data.

---

## Dataset

The dataset includes patient-level health and demographic information such as:

* Age
* Gender
* Hypertension
* Heart disease
* Average glucose level
* BMI (Body Mass Index)
* Smoking status

Target Variable:**

* `stroke` (1 = stroke, 0 = no stroke)



##  Data Preprocessing

The following steps were applied:

* Removed irrelevant features (e.g., ID)
* Handled missing values in BMI using mean/median imputation
* Converted categorical variables using one-hot encoding
* Standardized numerical features
* Split data into training and testing sets

---

## Handling Imbalanced Data

The dataset was highly imbalanced (very few stroke cases).

To address this:

* **SMOTE (Synthetic Minority Over-sampling Technique)** was applied on the training data
* This improved the model’s ability to detect stroke cases

---

##  Models Used

Three machine learning models were implemented and compared:

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Support Vector Machine (SVM)

---

## Evaluation Metrics

Since the dataset is imbalanced, accuracy alone is not sufficient.

The following metrics were used:

* Precision
* Recall
* F1-score
* Confusion Matrix

**Key Focus:**

* Recall for stroke cases (minimizing missed patients)

---

## Results & Insights

| Model               | Recall (Stroke=1) | Precision | Accuracy |
| ------------------- | ----------------- | --------- | -------- |
| Logistic Regression | **0.81**          | 0.17      | 0.75     |
| SVM                 | 0.50              | 0.16      | 0.81     |
| KNN                 | 0.37              | 0.14      | 0.82     |

### Key Findings:

* Logistic Regression achieved the highest recall for stroke detection
* KNN and SVM showed higher accuracy but failed to detect many stroke cases
* This highlights the importance of **recall over accuracy in medical applications**

---

##  Interpretation

The models demonstrate a common trade-off in healthcare machine learning:

* High recall → better detection of patients
* Low precision → more false alarms

In medical screening, **detecting real patients is more important than avoiding false positives**

---

## Conclusion

This project demonstrates how machine learning can be applied to healthcare data to support early detection of stroke risk.
It also highlights the importance of handling imbalanced datasets and choosing appropriate evaluation metrics.

---

## Author

Nadia Ravanbakhsh

---
