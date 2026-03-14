# Vehicle_Fuel_Efficiency_ML
Machine learning project that predicts vehicle fuel efficiency (MPG) using automotive specifications such as engine displacement, horsepower, and vehicle weight. The project demonstrates data preprocessing, exploratory analysis, regression modeling, and model evaluation using Python and scikit-learn.

# Abstract
This project applies supervised machine learning techniques to predict vehicle fuel efficiency using automotive specifications such as engine displacement, horsepower, and vehicle weight. The goal is to understand how vehicle characteristics influence fuel consumption and to develop predictive models using regression algorithms.

# Introduction
Fuel efficiency is an important factor in modern automotive engineering because it affects fuel consumption, environmental impact, and vehicle design decisions. With increasing concerns about climate change and fuel costs, predicting vehicle fuel efficiency has become a relevant problem for both researchers and automotive manufacturers.

Machine Learning techniques allow engineers to analyze large datasets and discover relationships between vehicle characteristics and fuel consumption. By learning patterns from historical vehicle data, models can estimate how efficient a vehicle will be based on its specifications.

In this project, a supervised machine learning approach is used to predict miles per gallon (MPG) using various engine and vehicle attributes such as engine size, horsepower, weight, and acceleration. The objective is to build predictive models and analyze which factors influence fuel efficiency the most.

This project builds predictive models using vehicle specifications to estimate miles per gallon (MPG). The analysis provides insights into how engineering factors such as engine size and vehicle weight affect fuel consumption.

# Dataset
The dataset used is the Auto MPG dataset from the UCI Machine Learning Repository.

Source:
https://archive.ics.uci.edu/ml/datasets/auto+mpg

Features include:
| Feature      | Description                       |
| ------------ | --------------------------------- |
| mpg          | fuel efficiency (target variable) |
| cylinders    | number of engine cylinders        |
| displacement | engine displacement               |
| horsepower   | engine power                      |
| weight       | vehicle weight                    |
| acceleration | acceleration capability           |
| model year   | manufacturing year                |
| origin       | region of production              |


Target variable:
MPG (miles per gallon).

# Methodology
The project follows a typical machine learning workflow:

Data loading and inspection
Data cleaning and handling missing values
Exploratory data analysis and visualization
Feature engineering
Model training using regression algorithms
Model evaluation and comparison

Two main models were used:
Linear Regression (baseline model)
Random Forest Regressor (non-linear model)
These models help compare simple statistical prediction with more advanced machine learning techniques.

# Results
The machine learning models were evaluated using common regression metrics such as:

RMSE (Root Mean Squared Error)
MAE (Mean Absolute Error)
R² Score

The Random Forest model achieved better prediction accuracy, suggesting that ensemble methods are more suitable for capturing complex relationships between vehicle characteristics and fuel efficiency.

Feature importance analysis also showed that the most influential variables were:

vehicle weight
engine displacement
horsepower

These variables play a major role in determining fuel efficiency.

# Conclusion
This project demonstrates how machine learning can be applied to analyze and predict vehicle fuel efficiency using engineering data. By examining vehicle attributes such as engine size, horsepower, and weight, it is possible to build predictive models that estimate fuel consumption with reasonable accuracy.

The analysis also highlights the importance of vehicle design factors in determining fuel efficiency. In particular, vehicle weight and engine characteristics were found to be the most influential features.

From an engineering perspective, these insights can support the development of more efficient vehicles and contribute to sustainable transportation research. The project also provides practical experience in data analysis, feature engineering, model development, and performance evaluation using Python and machine learning libraries.

Overall, this study illustrates how machine learning techniques can assist engineers in understanding complex relationships within automotive data and improving decision-making in vehicle design and efficiency optimization.

# Technologies Used
Python  
pandas  
scikit-learn  
matplotlib  
seaborn

# Author
Manish Parmar
