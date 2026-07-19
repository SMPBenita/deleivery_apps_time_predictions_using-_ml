# Delivery Time Prediction using Machine Learning

Predicting the time taken to deliver a food order from a set of
order- and environment-level features, using and comparing several
regression models.

## Overview

Online food delivery has grown rapidly over the last decade, and
delivery speed is one of the biggest drivers of customer
satisfaction. This project builds a machine learning model that
estimates delivery time from the conditions surrounding each order,
so the service can set more accurate expectations and identify what
slows deliveries down.

## Dataset

Each record describes one delivery. The features used to predict
delivery time include:

- Type of order
- Type of vehicle
- Condition of the vehicle
- Festival season (yes / no)
- Multiple deliveries (yes / no)
- Weather condition
- Road traffic intensity
- City

**Target variable:** time taken for the delivery.

## Approach

- Exploratory data analysis, followed by data preprocessing and
  visualisation of the key relationships.
- Trained and compared several regression models: Linear Regression,
  k-Nearest Neighbours, Ridge, Lasso, and Random Forest Regression.

## Results

Random Forest Regression performed best, achieving **89% accuracy**,
outperforming the linear and distance-based models on this dataset.

## Keywords

Prediction · Machine Learning · Regression · Random Forest · Food Delivery
