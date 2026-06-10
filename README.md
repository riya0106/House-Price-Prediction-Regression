# House Price Prediction Using Regression Models

## Overview

This project predicts house prices using regression models and the Ames Housing dataset. The goal was to estimate home sale prices based on property features such as overall quality, living area, garage size, basement area, number of rooms, and year built.

## Problem

Accurately predicting house prices can help buyers, sellers, real estate professionals, and financial institutions make better pricing decisions. This project explores how regression models can be used to understand which housing features influence sale prices.

## Tools & Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Workflow

* Explored the Ames Housing dataset
* Identified top features correlated with sale price
* Handled missing values
* Encoded categorical variables
* Scaled numerical features
* Split data into training and testing sets
* Trained and compared regression models
* Evaluated model performance using RMSE

## Models Used

* Linear Regression
* Ridge Regression
* Lasso Regression

## Key Findings

* OverallQual and GrLivArea had the strongest relationship with SalePrice.
* Larger homes and higher-quality homes generally sold for higher prices.
* Linear Regression, Ridge, and Lasso produced similar RMSE values.
* Regularization did not significantly improve performance, suggesting the selected features were already strong predictors.
* RMSE showed the model captured general pricing trends but still had room for improvement.

## Business Impact

This project demonstrates how machine learning can support real estate price estimation and improve data-driven decision-making. Predictive models like this can help identify important pricing factors, support property valuation, and improve market understanding.

Because housing data may reflect historical or socioeconomic bias, these models should be used responsibly and transparently.

## Full Report

For complete visualizations, detailed analysis, model evaluation, and findings, view the full project report:

📄 `House_Price_Prediction_Report.pdf`

## Dataset Reference

Kaggle House Prices: Advanced Regression Techniques
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques

---

⭐ Thank you for viewing this project.
