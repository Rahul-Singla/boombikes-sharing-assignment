# Bike Sharing Demand Prediction

## Overview
A linear regression model to predict daily bike rental demand for BoomBikes, supporting post-pandemic business recovery planning.

## Business Objectives
- Forecast bike demand after COVID-19 restrictions
- Identify significant factors influencing rental patterns
- Enable strategic business decisions based on data insights

## Technical Approach
- **Algorithm:** Multiple Linear Regression
- **Features:** Weather conditions, seasonal patterns, temporal factors
- **Target Variable:** Daily rental count (`cnt`)

## Key Findings
- **Positive Correlations:** Temperature, year-over-year growth, fall season
- **Negative Correlations:** Precipitation/snow, winter months
- **Minimal Impact:** Day of week

## Steps to Use
- Launch Jupyter Notebook or Google Colab
- Load assignment.ipynb
- Upload data.csv to your environment
- Execute all cells in sequence

## Installation
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels