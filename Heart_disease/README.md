# Heart Disease Prediction using Machine Learning

This repository presents an end-to-end machine learning pipeline for predicting the presence of heart disease using patient clinical data. The project focuses on feature engineering, statistical feature selection, and comparative evaluation of multiple classification algorithms.

---

## Objectives

- Develop a machine learning model for heart disease prediction.
- Perform exploratory data analysis and data preprocessing.
- Apply statistical feature selection using Chi-Square hypothesis testing.
- Compare the performance of multiple classification algorithms.
- Evaluate models using standard classification metrics.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

---

## Dataset Features

The dataset contains clinical attributes including:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- ST Depression
- Slope
- Number of Major Vessels
- Thalassemia

---

## Machine Learning Pipeline

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Label Encoding & One-Hot Encoding
- Chi-Square Feature Selection
- Pearson Correlation Analysis
- Feature Scaling
- Train-Test Split
- Model Training
- Model Evaluation

---

## Models Implemented

- Logistic Regression
- Naive Bayes
- K-Nearest Neighbors (KNN)
- Decision Tree
- Support Vector Machine (SVM)

---

## Feature Engineering

- Encoded categorical variables using appropriate encoding techniques.
- Applied Chi-Square hypothesis testing to identify statistically significant categorical features.
- Used Pearson Correlation to analyze relationships among numerical features.
- Standardized numerical features prior to training distance-based models.

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## Key Learnings

- Feature engineering and statistical feature selection significantly influence classification performance.
- Different machine learning algorithms respond differently to preprocessing techniques.
- Proper feature scaling improves the performance of distance-based models such as KNN and SVM.

---

## Future Improvements

- Random Forest and Gradient Boosting models
- Cross Validation
- Hyperparameter Optimization
- Feature Importance Analysis
- Model Explainability using SHAP/LIME