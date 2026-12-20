# Predicting-Solar-and-Wind-Power-Output-to-Better-Match-Energy-Demand

Hourly CAISO grid generation forecasting from weather data, using regression and neural network models. Final project for UC Riverside ECE 16 (Data Science for Engineering Applications), done with Neha Velempati.

## Overview
Solar and wind output depends on weather, not demand. This creates gaps between electricity supply and demand, which means fossil-fuel backup when supply falls short and wasted clean energy when it exceeds demand. This project models how weather conditions relate to hourly net generation on the CAISO grid.

## Data
- **EIA Open Data:** hourly CAISO demand and net generation, 2025
- **NSRDB:** hourly solar irradiance (GHI, DNI, DHI), temperature, and wind speed for a Riverside, CA location, 2025

## Method
1. Retrieved EIA data through its API and loaded the NSRDB export
2. Cleaned the data: fixed NSRDB headers, reshaped EIA data from long to wide, aligned timestamps, dropped mostly-empty columns, filled small gaps with the median
3. Merged the datasets on timestamp (2,500 hourly observations)
4. Selected features by correlation with net generation (10 candidate variables → 6 features)
5. Trained and tuned linear regression, polynomial regression, and a neural network
6. Tested PCA dimensionality reduction and Pearson correlation hypothesis tests

## Results
| Model | MSE | R² |
|---|---|---|
| Linear Regression | 0.357 | 0.645 |
| Polynomial Regression (degree 4) | 0.274 | 0.728 |
| ANN | 0.455 | 0.548 |

Polynomial regression (degree 4) on the original features performed best, raising test R² from 0.645 to 0.728. PCA hurt both regression models but helped the neural network. All six features were statistically significant (p < 0.001), and solar irradiance (GHI) had the strongest correlation with net generation.

## Limitations and Next Steps
- Only one year of data and one location
- Plan to add more years, regions, weather variables, and models

## Files
- `solar_wind_forecast.ipynb`: full analysis
- `docs/`: project slides

## Setup
Python with pandas, numpy, scikit-learn, TensorFlow/Keras, matplotlib, scipy, and requests. Set your EIA API key as an environment variable (`EIA_API_KEY`).
