# Ford Used Car Price Prediction

This repository implements a machine learning pipeline for predicting the resale price of Ford vehicles using Linear Regression. The project compares different categorical feature encoding techniques to study their impact on model performance.

---

## Objectives

- Predict the resale price of used Ford vehicles using machine learning.
- Compare Label Encoding and One-Hot Encoding for categorical variables.
- Build a reproducible preprocessing and regression pipeline.
- Evaluate the effect of encoding strategies on Linear Regression performance.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Dataset Features

The dataset contains information about Ford vehicles, including:

- Model
- Year
- Transmission
- Fuel Type
- Engine Size
- Mileage
- Tax
- MPG
- Price (Target)

---

## Machine Learning Pipeline

- Data Cleaning
- Exploratory Data Analysis
- Feature Selection
- Label Encoding
- One-Hot Encoding
- Train-Test Split
- Linear Regression
- Model Evaluation

---

## Models Implemented

### Linear Regression

Two independent Linear Regression models were trained using:

- Label Encoded Features
- One-Hot Encoded Features

The performance of both approaches was compared to analyze the influence of categorical feature representation.

---

## Evaluation Metrics

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## Key Learnings

- Different encoding techniques can significantly influence the performance of Linear Regression.
- One-Hot Encoding avoids introducing artificial ordinal relationships between categorical variables.
- Building a structured preprocessing pipeline improves model reproducibility and experimentation.

---

## Future Improvements

- Ridge Regression
- Lasso Regression
- Random Forest Regressor
- XGBoost
- Cross Validation
- Hyperparameter Tuning