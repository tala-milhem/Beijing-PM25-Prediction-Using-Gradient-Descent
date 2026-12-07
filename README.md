# Beijing PM2.5 Prediction Using Multiple Linear Regression

## Overview
An introductory Machine Learning project focused on predicting air pollution levels (PM2.5) in Beijing using Multiple Linear Regression optimized with Batch Gradient Descent.

## Dataset
- Source: UCI Machine Learning Repository
- Original observations: 43,824
- Observations after cleaning: 41,757
- Time period: 2010–2014
- Target variable: PM2.5 concentration

## Methodology
- Data cleaning and handling missing values
- One-hot encoding of categorical wind direction
- Feature standardization using StandardScaler
- Chronological 80/20 train-test split
- Multiple Linear Regression
- Batch Gradient Descent optimization

## Model Evaluation

| Metric | Result |
|---|---:|
| MAE | 56.80 |
| RMSE | 82.47 |
| R² | 0.2348 |

## Technologies & Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Google Colab

## Project Files

**Google Colab Notebook:** https://colab.research.google.com/drive/1ZiZWBFAJ0uSm-VpnjuI7vGHKwJcFr7n4?usp=sharing

**Presentation:** Coming soon!

## Conclusion
This project provided practical experience in regression modelling, gradient-based optimization, data preprocessing, and model evaluation. The results also highlight the challenges of predicting air pollution using a linear model.
