# Air Temperature Time Series Forecasting

## Project Overview
This project focuses on analyzing historical monthly mean air temperature data and forecasting future temperatures using statistical time-series models and machine learning techniques.

The objective is to identify temperature trends, seasonal patterns, compare forecasting models, and generate a 12-month temperature forecast with prediction intervals.

## Objectives
- Perform Exploratory Data Analysis (EDA).
- Analyze trends, seasonality, and stationarity.
- Preprocess and prepare time-series data.
- Build and compare multiple forecasting models.
- Perform hyperparameter tuning and model evaluation.
- Generate a 12-month temperature forecast with 95% prediction intervals.

## Technologies Used
- Python
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- XGBoost
- Jupyter Notebook

## Machine Learning & Forecasting Models
1. SARIMA
2. Holt-Winters Exponential Smoothing
3. Linear Regression
4. Random Forest Regressor
5. Gradient Boosting Regressor
6. XGBoost Regressor
7. SARIMAX

## Project Workflow
1. Dataset Collection and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis
4. Stationarity Testing
5. Feature Engineering
6. Model Building and Training
7. Hyperparameter Tuning
8. Model Comparison and Evaluation
9. Residual Diagnostics
10. 12-Month Future Temperature Forecasting

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Additional evaluation includes rolling-origin backtesting, Diebold-Mariano testing, and prediction interval coverage analysis.

## Dataset
Monthly Mean Air Temperature Dataset provided for the DataMites AI Capstone Project (PRAICP-1003).

Dataset contains:
- `Month`: Monthly observation date.
- `Mean_temp`: Average monthly air temperature.

## How to Run
1. Clone this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Run the notebook cells sequentially.

## Expected Outcome
A comparative analysis of multiple forecasting approaches and a 12-month forecast of future monthly mean air temperatures, supported by prediction intervals.

## Project Information
- **Project Code:** PRAICP-1003
- **Project Type:** Artificial Intelligence Capstone Project
- **Domain:** Time Series Forecasting

## Author
Reddy Leela Gude
