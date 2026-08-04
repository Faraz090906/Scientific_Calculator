# Medical Insurance Cost Prediction using Machine Learning

This repository presents a machine learning pipeline for predicting individual medical insurance charges using demographic and lifestyle information. The project emphasizes data preprocessing, feature engineering, and regression modeling to estimate healthcare costs.

---

## Objectives

- Develop a regression model to predict medical insurance charges.
- Perform exploratory data analysis to identify influential features.
- Apply feature engineering and categorical feature encoding.
- Build a reproducible machine learning pipeline using Scikit-learn.
- Evaluate model performance using standard regression metrics.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset Features

The dataset contains patient information including:

- Age
- Sex
- BMI
- Number of Children
- Smoking Status
- Region
- Insurance Charges (Target)

---

## Machine Learning Pipeline

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Missing Value Handling
- Label Encoding & One-Hot Encoding
- Train-Test Split
- Model Training
- Model Evaluation

---

## Models Implemented

- Linear Regression
- Ridge Regression
- Lasso Regression

---

## Feature Engineering

- Encoded categorical features using Label Encoding and One-Hot Encoding.
- Created BMI category features to capture non-linear relationships.
- Analyzed feature importance through correlation analysis.
- Compared different preprocessing strategies to improve model performance.

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## Key Learnings

- Feature engineering significantly improves regression performance.
- Proper encoding of categorical variables is essential for linear models.
- Regularization techniques help improve generalization and reduce overfitting.

---

## Future Improvements

- Random Forest Regressor
- XGBoost Regressor
- Hyperparameter Optimization
- Cross Validation
- Model Explainability using SHAP