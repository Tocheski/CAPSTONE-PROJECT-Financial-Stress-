# CAPSTONE-PROJECT-Financial-Stress- Group 220

#Team Members and Contributions

This project was completed collaboratively by two members of Group 220 as part of our Data Science and Machine Learning capstone project.

We shared responsibilities across the project, with each of us contributing to different stages of the analysis.

### Kingsley Nkemdi Ekechukwu (Ekeeblinks): Data Cleaning and Exploratory Data Analysis
•	Data cleaning and preprocessing of the original training and test datasets.
•	Identification and management of missing values, duplicate records, and inconsistencies.
•	Data quality assessment and preparation of cleaned datasets for subsequent analysis.
•	Exploratory Data Analysis (EDA) to understand the underlying data structure and distributions.
•	Generation of visualisations to explore relationships, patterns, trends, and potential associations between variables and the target outcome.
•	Preparation and provision of cleaned datasets for feature engineering and model development


### Tochukwu Ifeanyichukwu Onuigbo (Tocheski): Feature Engineering, Machine Learning Modelling and Prediction
•	Feature engineering, including the development of 56 additional features to capture customer liquidity patterns, transaction behaviour, cash inflows and outflows, balance fluctuations, and changes in financial activity over time.
•	Preparation of numerical and categorical features for machine learning.
•	Development and evaluation of three machine learning models: Logistic Regression, Random Forest, and Extreme Gradient Boosting (XGBoost).
•	Implementation of model validation using stratified train-validation splitting and five-fold stratified cross-validation.
•	Model performance evaluation using Log Loss and ROC-AUC, in accordance with the project's competition scoring criteria.
•	Comparison of model performance and selection of XGBoost as the best-performing model.
•	Feature importance analysis to identify the variables most influential in predicting future liquidity stress.
•	Probability calibration assessment to evaluate the reliability of model predictions.
•	Training of the final XGBoost model using the complete labelled training dataset.
•	Generation and validation of predicted probabilities for the test dataset.
•	Preparation and export of the final prediction submission file.
•	Documentation of the modelling workflow, evaluation results, findings, and limitations of the project.

##Project Objective
To develop and evaluate machine-learning classification models that predict the probability of a customer experiencing liquidity stress within the next 30 days using historical mobile money transaction data.
## Dataset Description
The project uses two datasets:
Dataset	Records	Original Columns
Training	40,000	184
Test	30,000	183
#Target Variable
liquidity_stress_next_30d
The target is a binary variable:
•	1 – Customer experiences liquidity stress within the next 30 days.
•	0 – Customer does not experience liquidity stress within the next 30 days.
Target Distribution
•	No liquidity stress (0): 34,000 records (85%).
•	Liquidity stress (1): 6,000 records (15%).

The dataset contains several categories of information:
•	Demographics: Age and gender.
•	Customer characteristics: Region, smartphone ownership, customer segment, and earning pattern.
•	Financial activity: Average revenue per user and 90-day activity rate.
•	Transaction behaviour: Deposits, withdrawals, transfers, merchant payments, and bill payments.
•	Monthly financial indicators: Transaction activity and average daily balances across six months.
## Data Preparation and Feature Engineering
Data preparation and feature engineering were performed to improve the representation of customers' financial behaviour.
Data Preparation
•	Loaded the training and test datasets.
•	Separated the target variable from predictor variables.
•	Excluded the unique customer ID from model training while retaining it for prediction identification.
•	Identified numerical and categorical variables.
•	Applied median imputation to numerical features and most-frequent imputation to categorical features.
•	Applied one-hot encoding to categorical variables for model compatibility.
## Feature Engineering
A total of 56 additional features were developed to capture important patterns in customer financial activity.
These included:
1.	Balance indicators: Six-month average balance, minimum balance, balance variability, absolute balance change, and percentage balance change.
2.	Monthly cash-flow indicators: Total inflows, total outflows, net cash flow, and inflow-to-outflow ratios.
3.	Transaction activity indicators: Monthly inflow and outflow transaction volumes and total transaction volume.
4.	Behavioural change indicators: Changes in net cash flow, inflow-to-outflow ratios, and transaction volumes across the six-month period.
5.	Zero-outflow indicators: Monthly flags identifying periods with no recorded outflow transactions.
These engineered features were intended to capture changes in customers' liquidity patterns and financial activity.

## Model Development
Three supervised machine-learning classification algorithms were developed and evaluated:
1.	Logistic Regression: Used as the baseline classification model.
2.	Random Forest: Applied to capture nonlinear relationships and interactions among financial and demographic features.
3.	XGBoost (Extreme Gradient Boosting): Used as the advanced boosting model to improve predictive performance.
## Model Evaluation Metrics
The models were evaluated using two metrics:
•	Log Loss (60%): Measures the accuracy of predicted probabilities, penalising predictions that are confidently incorrect.
•	ROC-AUC (40%): Measures the model's ability to distinguish between customers who experience liquidity stress and those who do not.

A lower competition score indicates better predictive performance.

## Validation Strategy
An 80:20 stratified train-validation split was initially used to compare the models.
The best-performing model, XGBoost, was subsequently evaluated using five-fold stratified cross-validation to assess its predictive performance across multiple data splits.
## Model Performance and Results
Validation Performance

Model	Log Loss	ROC-AUC	Competition Score
Logistic Regression	0.37080	0.76779	0.31536
Random Forest	0.33125	0.82554	0.26854
XGBoost	0.27814	0.88350	0.21348

XGBoost achieved the best performance among the three models, demonstrating improved probability prediction and discrimination between customers with and without liquidity stress.

## Five-Fold Cross-Validation
The XGBoost model was further evaluated using five-fold stratified cross-validation.
Metric	Cross-Validation Result
Log Loss	0.27350
ROC-AUC	0.88458
Competition Score	0.21027

The cross-validation results were consistent with the initial validation performance, providing additional evidence of the model's predictive performance.

## Feature Importance
Feature importance analysis identified several influential predictors, including:
•	Monthly inflow-to-outflow ratios.
•	Six-month balance percentage change.
•	Six-month absolute balance change.
•	Monthly total inflows.
•	Monthly net cash flow.
•	Changes in net cash flow over time.
These results suggest that cash-flow patterns and changes in account balances are important predictive signals for identifying potential liquidity stress.
## Final Prediction
Following model evaluation, the XGBoost classifier was selected as the final model and retrained using the complete labelled training dataset of 40,000 records.
The model generated predicted probabilities for all 30,000 records in the test dataset.
The prediction file was saved as:
Outputs/xgboost_submission.csv


