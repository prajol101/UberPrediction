# Uber Price Prediction Project

## Overview

This project is a Machine Learning application designed to predict Uber fare amounts based on trip details. By analyzing the Uber Pickups dataset, the model estimates fare prices using features such as pickup and dropoff locations, time of day, and passenger count.

## Features

- **Data Preprocessing**: Cleaning and handling missing values in the dataset.
- **Feature Engineering**:
  - Extraction of date and time features (Year, Month, Weekday, Hour).
  - Calculation of geodesic distance between pickup and dropoff points.
- **Machine Learning Models**: Implementation of regression algorithms including:
  - Linear Regression
  - Ridge Regression
  - Lasso Regression
  - ElasticNet

## Technologies Used

- **Python**: Core programming language.
- **Libraries**: Pandas, NumPy, Scikit-learn, Statsmodels, Seaborn, Matplotlib, Geopy.
- **Jupyter Notebook**: For interactive development and data analysis.
