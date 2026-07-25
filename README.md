# World Cup 2026: Match Result Prediction

## Overview
This repository contains two machine learning projects focused on applying supervised learning techniques to predicting results for Fifa World Cup 2026 Matches.

Each project follows the machine learning workflow:

- Data exploration and analysis
- Data preprocessing
- Model development
- Model evaluation
- Interpretation of results


# Project 1: Predicting Match Results from Match Stats
## Problem Description
The goal of the project is to predict the outcome of a match using machine learning models based on differential in:
- xG (expected goals),
- Possession,
- Shots,
- Shots on Target,
- Corners,
- Fouls,
- Saves,
- Offsides,

from the match itself, as a retrospective analysis.

## Methods
Models Used:
- Logistic Regression
- Decision Tree

Techniques:
- Data preprocessing/data analysis
- Cross Validation over 5 Folds

## Evaluation
Models were evaluated using:
- Accuracy
- Confusion Matrix

## Results
Accuracy Scores:
- Logistic Regression Model: 61.88%
- Decision Tree Model: 60.32%

Best Model:
- Logistic Regression Model

Key Finding:
- Both models improved over the baseline of each outcome, with the logistic regression model performed slightly better than the tree model. This suggests that the features relationship to outcome is linear. 
- Confusion matrix found that both models predicted true Wins and true Losses well, however it struggled with predicting true Draws.


# Project 2: Predicting Match Results from Historical Matches
## Problem Description
The goal of the project is to predict the outcome of a match using machine learning models based on differential in:
- Goals
- Shots
- Shots on Target
- Team Elo Rankings (Strength upon matchday)

Each team's statistic is calculated as the average of their previous 7 matches played. For each match played, the values for each of these statistics are subtracted, giving way to the features.

## Methods
Models Used:
- Logistic Regression
- Decision Tree

Techniques:
- Data preprocessing/data analysis
- Cross Validation over 5 Folds

## Evaluation
Models were evaluated using:
- Accuracy
- Confusion Matrix

## Results
Accuracy Scores:
- Logistic Regression Model: 50.1%
- Decision Tree Model: 42.9%

Best Model:
- Logistic Regression Model

Key Finding:
- Both models improved over the baseline of each outcome. The logistic regression performed better than the tree model, suggesting that the features to outcome relationship is linear. 
- For both models, the confusion matrix showed true Wins and true Losses predicted with increasing accuracy. However, both models in each   
- Predicting draws for both models in both of the cases was difficult, potentially due to less Draws being present in the dataset. To combat this, a balanced class weight was added to each of the models, which increases the cost for misclassification of the "Draw" outcome. 


# Technologies Used
The projects were developed using:
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- Matplotlib