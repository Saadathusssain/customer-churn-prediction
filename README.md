# Customer Churn Prediction

## Project Overview
An end-to-end machine learning project designed to predict whether a telecommunications customer is likely to leave the company based on their demographic information, subscribed services, and billing history.

## Objectives
- Identify factors associated with customer churn.
- Compare multiple machine learning algorithms.
- Improve model performance through hyperparameter tuning.
- Build a reusable prediction pipeline.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Dataset
The IBM Telco Customer Churn dataset contains 7,043 customer records and 21 original columns.

Download: https://www.kaggle.com/datasets/blastchar/telco-customer-churn

Save the dataset as `data/churn.csv`.

## Machine Learning Models
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Project Workflow
1. Data loading and exploration
2. Exploratory data analysis
3. Data cleaning
4. Feature encoding and scaling
5. Model training
6. Model evaluation and comparison
7. Five-fold cross-validation
8. Hyperparameter tuning using GridSearchCV
9. Model serialization
10. Customer churn prediction

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The baseline Logistic Regression model achieved approximately 80.38% test accuracy. Hyperparameter tuning was performed using F1-score as the optimization metric.

## Installation
Install the required dependencies:

`pip install -r requirements.txt`

Open the notebook inside the notebooks directory and execute the cells sequentially.

## Future Improvements
- Deploy the model using FastAPI.
- Develop an interactive prediction dashboard.
- Explore additional classification algorithms.
- Evaluate probability calibration and decision thresholds.

## Author
Saadat Hussain

BS Artificial Intelligence | Machine Learning Developer