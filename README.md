
## README for the mushroom project

```markdown
# Mushroom Toxicity Classification

A machine learning project that classifies mushrooms as **edible** or **poisonous** using the UCI Mushroom dataset, with comparative analysis across multiple supervised learning models.

## Overview

This project investigates how effectively classical machine learning algorithms can distinguish between edible and poisonous mushrooms using categorical mushroom features from the **UCI Agaricus–Lepiota Mushroom dataset**.

The workflow covers the full machine learning pipeline, including:
- data preprocessing
- categorical encoding
- hyperparameter tuning
- feature selection
- dimensionality reduction
- model evaluation on an unseen test set

The project compares several classification approaches to determine which models perform best and how performance changes when the feature space is reduced.

## Dataset

The project uses the **UCI Mushroom dataset**, which contains:
- **8,124 samples**
- **22 categorical features**
- Binary target variable:
  - `e` = edible
  - `p` = poisonous

The dataset includes mushroom characteristics such as:
- cap shape
- cap color
- bruises
- odor
- gill size
- stalk features
- spore-print color
- habitat

## Models Used

The following machine learning models were implemented and evaluated:
- K-Nearest Neighbors (KNN)
- Decision Tree
- Gaussian Naive Bayes
- Bernoulli Naive Bayes
- Multinomial Naive Bayes

## Methods Applied

### Preprocessing
- Missing value handling
- Categorical encoding
- Stratified train-test split

### Model Development
- Hyperparameter tuning with GridSearchCV
- Comparative model training
- Performance testing on unseen data

### Feature Engineering
- Mutual Information feature selection
- SelectKBest
- Principal Component Analysis (PCA)

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- AUC

## Key Results

The strongest results were achieved by **KNN** and **Decision Tree** models.

### Best-performing outcomes
- **KNN:** 100% accuracy
- **Decision Tree:** 100% accuracy
- **KNN with feature selection:** 100% accuracy
- **KNN without odor feature:** 100% accuracy
- **KNN with PCA:** approximately 99.94% accuracy

These results show that the dataset is highly separable and that traditional machine learning methods can perform extremely well even after dimensionality reduction or feature removal.

## Technologies Used

- Python
- Jupyter Notebook
- scikit-learn
- NumPy
- Pandas
- Matplotlib

## Suggested Repository Structure

```bash
mushroom-toxicity-classification/
│── notebook.ipynb
│── report.pdf
│── requirements.txt
│── data/
│── images/
└── README.md
