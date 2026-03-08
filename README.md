# House Price Prediction

This project focuses on predicting residential home prices based on a wide set of features (81 in total), including structural details, location, and condition. Using a combination of Exploratory Data Analysis (EDA), feature engineering, and robust machine learning models like XGBoost, the project aims to provide accurate price estimations.

## Project Overview

The prediction of house prices is a classic regression problem. This repository contains the data, analysis, and models built to achieve this goal.

### Key Features
- **Comprehensive EDA**: Understanding data distribution and feature importance.
- **Missing Value Handling**: Cleaning and imputing data for model readiness.
    ![Missing Value Analysis](images/missingValueBarPlot.png)
- **Feature Selection**: Using correlation analysis to keep strictly relevant indicators.
    ![Correlation Heatmap](images/HeatMap.png)
- **Model Comparison**: Evaluation of Linear Regression vs. XGBoost.

## Workflow

1.  **Data Loading**: Importing the 1460-row dataset with 81 columns.
2.  **Data Cleaning**: 
    - Dropping redundant columns (`Id`).
    - Removing features with high missing value counts (e.g., `Alley`, `PoolQC`, `Fence`).
    - Imputing values for critical features like `LotFrontage` and `MasVnrArea`.
3.  **Preprocessing**: Categorical data encoding using `LabelEncoder`.
4.  **Model Training**:
    - **Linear Regression**: A baseline model for predicting linear relationships.
    - **XGBoost Regressor**: A gradient boosting technique for high-performance prediction.

## Results

The models were evaluated using Median Absolute Error (MAE) and the R² score.

| Model | Median Absolute Error | R² Score |
| :--- | :--- | :--- |
| Linear Regression | 17,363.07 | 0.81 |
| **XGBoost Regressor** | **12,498.15** | **0.89** |

*Note: XGBoost outperformed the baseline Linear Regression model significantly.*

## How to Run

1.  Clone the repository.
2.  Ensure you have the necessary dependencies installed:
    ```bash
    pip install pandas numpy matplotlib seaborn xgboost scikit-learn joblib
    ```
3.  Open and run the `main.ipynb` Jupyter notebook.

## Authors
- Developed as part of a Machine Learning project for House Price Prediction.
