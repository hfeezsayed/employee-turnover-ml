# 📊 Employee Turnover Prediction (Machine Learning Project)

## 🧠 Project Overview

This project focuses on predicting employee turnover using Machine Learning techniques. The goal is to help organizations proactively identify employees who are likely to leave and take necessary retention actions.

---

## 🎯 Objectives

- Perform data quality checks
- Conduct Exploratory Data Analysis (EDA)
- Identify key factors influencing employee turnover
- Perform clustering to understand employee behavior
- Handle class imbalance using SMOTE
- Train and evaluate multiple ML models
- Recommend business strategies to reduce employee attrition

---

## 📁 Project Structure

```
employee_turnover/
│
├── data/
│   └── HR_comma_sep.csv
│
├── notebooks/
│   ├── eda.ipynb
│   ├── 03_clustering.ipynb
│   ├── 04_model_preprocessing.ipynb
│   ├── 05_model_training.ipynb
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Description

The dataset contains employee-related information such as:

- satisfaction_level
- last_evaluation
- number_project
- average_montly_hours
- time_spend_company
- Work_accident
- promotion_last_5years
- Department
- salary
- left (Target Variable)

---

## 🔍 Key Steps

### 1. Data Cleaning

- Checked for missing values
- Removed duplicates

### 2. Exploratory Data Analysis (EDA)

- Correlation heatmap
- Distribution plots
- Turnover analysis

### 3. Clustering (K-Means)

- Segmented employees who left into 3 clusters
- Identified behavioral patterns

### 4. Data Preprocessing

- Converted categorical variables using one-hot encoding
- Applied train-test split (80:20)
- Handled class imbalance using SMOTE

### 5. Model Training

- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier
- Used 5-fold cross-validation

### 6. Model Evaluation

- ROC-AUC Score
- Confusion Matrix
- Recall-focused evaluation

### 7. Business Insights

- Categorized employees into risk zones:
  - Safe
  - Low Risk
  - Medium Risk
  - High Risk

- Suggested retention strategies

---

## 🏆 Best Model

Gradient Boosting Classifier performed best based on:

- Higher ROC-AUC score
- Better recall for predicting employee turnover

---

## 💡 Key Insights

- Low satisfaction is a major factor in employee turnover
- High-performing but dissatisfied employees are at high risk
- Long working hours contribute to attrition
- Lack of promotions impacts retention

---

## 🚀 Business Value

This model helps HR teams:

- Predict employee attrition early
- Take proactive retention actions
- Reduce hiring and training costs

---

## ⚙️ Installation

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

1. Open Jupyter Lab
2. Run notebooks in sequence:
   - EDA
   - Clustering
   - Preprocessing
   - Model Training

---

## 📌 Future Improvements

- Hyperparameter tuning
- Deployment using Flask/Streamlit
- Real-time prediction system

---

## 👨‍💻 Author

Your Name
Hafeez Ali

---

## ⭐ If you like this project

Give it a star on GitHub!
