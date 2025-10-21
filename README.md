This project uses machine learning to predict whether an individual is likely to have diabetes based on lifestyle and health factors such as BMI, blood pressure, cholesterol, and physical activity. The data is sourced from the CDC Behavioral Risk Factor Surveillance System (BRFSS 2015), which contains over 250,000 health survey records.

The main goal is to build a model that can identify high-risk individuals and highlight the most important health indicators influencing diabetes.

 Project Overview

Objective: Develop a predictive model that classifies individuals as diabetic or non-diabetic using key health indicators.

Dataset: CDC BRFSS Diabetes Health Indicators (2015)

Tech Stack: Python, Pandas, Scikit-learn, Imbalanced-learn, Matplotlib, Seaborn

Approach:

Performed data cleaning and EDA to explore patterns and correlations

Applied SMOTE to handle class imbalance

Trained and compared Logistic Regression, Random Forest, and SVM models

Evaluated models using accuracy, F1-score, and ROC-AUC

Identified top predictors like BMI, General Health, HighBP, and Physical Activity

Outcome: The Random Forest model achieved the highest performance with an ROC-AUC of ~0.90, providing strong predictive capability for diabetes risk.
