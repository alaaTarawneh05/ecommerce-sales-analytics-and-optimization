# E-Commerce Sales Analytics and Optimization

An end-to-end data analytics and machine learning project for analyzing, predicting, and optimizing e-commerce sales using statistical analysis, feature engineering, regression, time series forecasting, deep learning, and optimization techniques.

## Project Overview

This project analyzes an e-commerce sales dataset to identify patterns in product categories, customer segments, pricing, discounts, marketing spend, and units sold. The workflow combines exploratory data analysis and statistical methods with multiple predictive and optimization approaches to model sales behavior and improve decision-making.

The project covers the complete analytical workflow, including data exploration, descriptive statistics, outlier detection, feature engineering, feature selection, sales prediction, time series forecasting, deep learning, and optimization.

## Data Analysis

The dataset is analyzed using descriptive and exploratory statistical techniques, including:

- Frequency distributions for product categories and customer segments
- Measures of central tendency, including mean, median, and mode
- Measures of dispersion, including range, variance, and standard deviation
- Percentiles and quartiles
- Outlier detection using the Interquartile Range (IQR) method
- Contingency table analysis between product categories and customer segments

The project also includes visualizations such as:

- Customer segment distribution
- Units sold boxplots
- Customer segment vs. units sold analysis
- Discount vs. units sold relationships

## Data Preprocessing and Feature Engineering

The preprocessing pipeline includes:

- Missing value checking
- Label encoding for categorical features
- Date conversion and temporal feature extraction
- Day, month, and weekday feature generation
- Feature standardization using StandardScaler
- Train-test splitting

## Feature Selection

Multiple feature selection techniques are applied to identify the most relevant variables for predicting units sold.

### SelectKBest

A filter-based approach is used to select the top features based on the F-test for regression.

### Sequential Feature Selection

A wrapper-based forward selection approach is used with Linear Regression to select the most relevant features.

## Sales Prediction

### Linear Regression

A Linear Regression model is trained to predict `Units_Sold` based on the processed e-commerce features.

Model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Actual and predicted values are also visualized to evaluate prediction performance.

## Time Series Forecasting

The project applies Exponential Smoothing to forecast sales over time using the historical `Units_Sold` values.

The forecasting model uses a smoothing factor to generate sequential sales forecasts and is evaluated using:

- MAE
- MSE
- RMSE
- R² Score

The results are visualized by comparing original sales values with the generated forecasts.

## Deep Learning with LSTM

An LSTM-based deep learning model is implemented to predict units sold.

The workflow includes:

- Reshaping the input data for sequential model processing
- Building an LSTM layer with 50 units
- Adding a Dense regression output layer
- Training with the Adam optimizer
- Using Mean Squared Error as the loss function
- Training for multiple epochs
- Comparing predicted and actual sales values

## Optimization Techniques

The project also investigates optimization methods for minimizing sales prediction error.

### Linear Optimization

A linear prediction function is optimized using numerical optimization to identify feature weights that minimize the Mean Squared Error between predicted and actual units sold.

The optimization uses:

- SciPy `minimize`
- Bounded model weights
- Mean Squared Error as the objective function

### Genetic Algorithm

A Genetic Algorithm is implemented to search for optimized model weights using evolutionary operations.

The algorithm includes:

- Population initialization
- Fitness evaluation using MSE
- Selection of high-performing solutions
- Crossover
- Mutation
- Multiple optimization runs

The Genetic Algorithm results are compared with the linear optimization approach using:

- MSE comparison
- Convergence visualization
- Boxplot comparison

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Statsmodels
- SciPy

## Key Concepts

- Data Analytics
- Exploratory Data Analysis
- Descriptive Statistics
- Outlier Detection
- Feature Engineering
- Feature Selection
- Regression
- Linear Regression
- Time Series Forecasting
- Exponential Smoothing
- Deep Learning
- LSTM
- Optimization
- Genetic Algorithms
- Evolutionary Computing
