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
- Generate a 12-month future temperature forecast with 95% prediction intervals.

## Technologies Used
- Python
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Statsmodels
- XGBoost
- Jupyter Notebook

## Forecasting Models
- SARIMA
- Holt-Winters Exponential Smoothing
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor
- SARIMAX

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
10. 12-Month Future Forecasting

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Rolling-Origin Backtesting
- Diebold-Mariano Test
- Prediction Interval Coverage

## Dataset
Monthly Mean Air Temperature Dataset provided for the DataMites AI Capstone Project.

**Features:**
- `Month`: Monthly observation date.
- `Mean_temp`: Average monthly air temperature.

## How to Run

Clone the repository:

```bash
git clone https://github.com/ReddyLeelaGude/PRAICP-1003-Air-Temperature-Time-Series-Forecasting.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

## Expected Outcome
A comparative analysis of forecasting models and a 12-month prediction of future monthly mean air temperatures with prediction intervals.

## Project Information
- **Project Code:** PRAICP-1003
- **Project Type:** AI Capstone Project
- **Domain:** Time Series Forecasting

## Author
**Reddy Leela**

## GitHub Repository
[Air Temperature Time Series Forecasting](https://github.com/ReddyLeelaGude/PRAICP-1003-Air-Temperature-Time-Series-Forecasting)
