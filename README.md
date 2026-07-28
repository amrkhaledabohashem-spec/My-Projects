<div align="center">

# 🏦 Loan Approval Prediction

### End-to-End Machine Learning Project for Predicting Loan Approval Decisions

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)]()
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=flat-square&logo=scikitlearn)]()
[![XGBoost](https://img.shields.io/badge/XGBoost-Boosting-blue?style=flat-square)]()
[![Gradio](https://img.shields.io/badge/Gradio-Interface-FF6F00?style=flat-square)]()

A complete Machine Learning pipeline that predicts whether a loan application should be **Approved** or **Rejected** using applicant financial and demographic information.

</div>

---

# Overview

Banks evaluate multiple applicant attributes before approving a loan. This project automates that process by building and comparing several Machine Learning classification models to identify the most accurate predictor.

The notebook covers the entire workflow—from raw data preprocessing to deploying the final model through a Gradio web interface.

---

# Features

- Data Cleaning
- Missing Value Handling
- Duplicate Detection
- Outlier Detection
- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Feature Scaling
- SMOTE for Imbalanced Data
- Multiple Classification Models
- Model Comparison
- Best Model Selection
- Gradio Deployment

---

# Machine Learning Pipeline

```
Dataset
   │
   ▼
Cleaning
   │
   ▼
EDA
   │
   ▼
Feature Engineering
   │
   ▼
Scaling
   │
   ▼
SMOTE
   │
   ▼
Model Training
   │
   ▼
Evaluation
   │
   ▼
Best Model
   │
   ▼
Gradio Interface
```

---

# Models

The following algorithms were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- Gaussian Naive Bayes
- Gradient Boosting
- XGBoost
### 

| Model                   | Accuracy | Precision | Recall | F1-score |
|-------------------------|----------|-----------|--------|----------|
| Logistic Regression     | 0.91     | 0.99      | 0.90   | 0.94     |
| Random Forest           | 0.99     | 0.99      | 0.98   | 0.99     |
| XGBoost                 | 0.99     | 0.99      | 0.98   | 0.99     |
| KNN                     | 0.96     | 0.98      | 0.97   | 0.97     |
| SVM                     | 0.97     | 0.99      | 0.97   | 0.98     |

- Built a simple dashboard for insights  

---

# Technologies

| Category | Tools |
|----------|-------|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Boosting | XGBoost |
| Data Balancing | SMOTE |
| Deployment | Gradio |

---

# Project Structure

```
Loan-Approval-Prediction/
│
├── Loan Approval Prediction.ipynb
├── requirements.txt
├── README.md
└── dataset/
```

---

# Installation

```bash
git clone https://github.com/your-username/loan-approval-prediction.git

cd loan-approval-prediction

pip install -r requirements.txt

jupyter notebook
```

---

---