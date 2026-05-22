# Employee Recruitment Prediction

## Overview
This repository contains a comprehensive machine learning project aimed at predicting employee job changes. Using demographic, educational, and professional background data, this project models the likelihood of candidates seeking new job opportunities. The primary predictive models explored and optimized in this project are Decision Trees and Random Forests.

## Objective
The goal is to help companies optimize their recruitment and retention strategies by accurately identifying candidates who are looking for a job change. This reduces hiring costs, improves candidate targeting, and provides actionable insights into employee turnover factors.

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Conducted in-depth data profiling to understand feature distributions.
- Handled missing values and performed categorical encoding for features such as education level, major discipline, and company type.
- Analyzed the target variable distribution to identify class imbalances.

### 2. Data Preprocessing & Resampling
- Addressed target class imbalance using **SMOTE** (Synthetic Minority Over-sampling Technique) to ensure the models do not become biased toward the majority class.
- Ensured strict data leakage prevention by applying resampling techniques exclusively to the training dataset.

### 3. Model Development & Hyperparameter Tuning
- **Decision Tree Classifier**: Built an interpretable tree-based model. Extracted and visualized decision rules to understand intuitive patterns in candidate behavior.
- **Random Forest Classifier**: Developed an ensemble model to reduce variance and improve generalization.
- **GridSearchCV**: Systematically performed exhaustive hyperparameter tuning (e.g., max depth, min samples split, n_estimators) using cross-validation to identify the optimal configuration for both models.

### 4. Evaluation & Insights
- Compared model performances using robust metrics. 
- Extracted and visualized **Feature Importance** from the Random Forest model to determine the most significant drivers of job change (e.g., city development index, relevant experience, training hours).
- Formulated business recommendations based on model outcomes to support data-driven HR strategies.

## Technologies Used
- **Python** for core programming.
- **Pandas & NumPy** for data manipulation and numerical computations.
- **Matplotlib & Seaborn** for statistical data visualization.
- **Scikit-Learn** for machine learning algorithms, cross-validation, and metrics.
- **Imbalanced-Learn (imblearn)** for handling imbalanced datasets with SMOTE.

## Repository Structure
- `ML4DS-240112-Assignment3.ipynb`: The main Jupyter Notebook containing the end-to-end data science pipeline, from data cleaning to model evaluation.
- `README.md`: Project documentation.

## How to Run
1. Ensure you have Python installed along with the required libraries (`pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `imblearn`).
2. Clone the repository.
3. Open the Jupyter Notebook to run the cells sequentially and view the analysis.
