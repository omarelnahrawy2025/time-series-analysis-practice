# Time-Series Analysis and Feature Engineering

## Project Overview

This project was developed as part of my research traineeship at the Lithuanian Energy Institute, focusing on Machine Learning-Based Prediction of Smart Grid Flexibility Requirements.

The objective is to develop practical skills in time-series analysis, understand temporal data behaviour and prepare datasets for future machine learning applications.

## Datasets

### Airline Passengers

- Monthly airline passenger observations from 1949 to 1960.
- Investigation of long-term trends and annual seasonality.
- Stationarity testing and data transformation.

[Dataset Source](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv)

### Household Electricity Consumption

- More than two million minute-level electrical measurements.
- Hourly resampling and missing-value handling.
- Investigation of daily, weekly and annual consumption patterns.
- Electricity demand forecasting preparation.

[Dataset Source](https://www.kaggle.com/raghvendrat/uci-household-energy-demand-consumption-dataset)

## Time-Series Analysis Techniques

- Trend analysis.
- Seasonality analysis.
- Seasonal decomposition.
- Rolling statistics.
- Augmented Dickey-Fuller test.
- First-order and seasonal differencing.
- Autocorrelation (ACF).
- Partial autocorrelation (PACF).

## Feature Engineering

- Historical lag features.
- Rolling averages.
- Rolling standard deviations.
- Calendar features.
- Cyclical encoding.
- Feature correlation analysis.
- Chronological train-test splitting.
- Prevention of future information leakage.

## Python Libraries

- Pandas — Data manipulation and time-series processing.
- NumPy — Numerical calculations.
- Matplotlib — Data visualisation.
- Seaborn — Statistical visualisation.
- Statsmodels — Statistical time-series analysis.

## Key Outcomes

- Developed practical experience in time-series analysis.
- Investigated temporal patterns and statistical properties.
- Created historical and calendar-based input features.
- Prepared datasets for future supervised machine learning applications.

## Limitations

Strict historical rolling window requirements reduced the number of available electricity consumption observations.

Future work should investigate alternative missing-value handling strategies and evaluate forecasting performance using chronological validation.

## Future Work

- Electricity demand forecasting.
- Machine learning model development.
- Renewable energy generation forecasting.
- Smart grid flexibility requirements prediction.

## Research Institution

Lithuanian Energy Institute (LEI).
