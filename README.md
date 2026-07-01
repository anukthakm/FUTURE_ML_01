# Task 1: Sales & Demand Forecasting for Businesses

## Overview
This project builds a machine learning model to forecast future sales
based on historical business data. It was completed as part of the
Future Interns Machine Learning Internship (2026).

## Dataset
- Source: Store Sales - Time Series Forecasting (Kaggle)
- Link: https://www.kaggle.com/competitions/store-sales-time-series-forecasting
- Filtered to: Store 1, Beverages category
- 1,684 days of daily sales data (2013–2017)
- Note: Dataset not included due to file size limits.
  Download train.csv from the link above and place it in the project folder.

## Tools & Libraries
- Python 3.14
- Pandas, NumPy
- Scikit-learn (RandomForestRegressor)
- Matplotlib
- Statsmodels
- Jupyter Notebook

## Key Steps
1. Loaded and cleaned historical sales data
2. Created time-based features (year, month, day, day of week)
3. Split data by time (train: before 2017, test: 2017 onwards)
4. Trained a Random Forest Regression model
5. Evaluated using MAE and RMSE
6. Visualized actual vs predicted sales
7. Forecasted next 30 days of future sales

## Results
- MAE: 366 units (~17% of average daily sales)
- RMSE: 494 units
- Average daily sales: 2,173 units

## Key Insights
- Year was the strongest predictor (long-term growth trend)
- Day of week significantly influences sales (weekly patterns)
- Month captures seasonal demand shifts
- The store should plan higher inventory during peak weekdays

## How to Run
1. Clone this repository
2. Install dependencies: pip install pandas numpy matplotlib scikit-learn statsmodels jupyter
3. Download train.csv from the Kaggle link above
4. Place train.csv in the project folder
5. Open task1.ipynb in Jupyter or VS Code
6. Run all cells in order

## Deliverable
A sales forecast model with clear visualizations and
business-ready insights suitable for store owners and business managers.

## Deliverable
A sales forecast model with clear visualizations and
business-ready insights suitable for store owners and business managers.
