# Customer Retention Predictor

A Machine Learning web application that predicts whether a telecom customer is likely to stay with the company or leave (churn).

## Project Overview

This project uses Logistic Regression to analyze customer demographics, subscription details, and billing information to predict customer retention.

## Features

- Customer retention prediction
- Interactive Streamlit web interface
- Real-time predictions
- Data preprocessing and scaling
- Machine Learning model deployment

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-Learn
- Streamlit
- Joblib

## Dataset

Telco Customer Churn Dataset

## Model Performance

- Algorithm: Logistic Regression
- Accuracy: 80.3%

## Project Structure

```
customer-retention-predictor/
│
├── app_churn.py
├── customer_churn_model.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── sourceCODDE.ipynb
```
## Live Demo

🚀 Streamlit App:

https://customer-retention-predictor-jnq9wj3gv27y2ifxefvt4r.streamlit.app

## Installation

```bash
git clone https://github.com/hackerAshutosh-56/customer-retention-predictor.git
cd customer-retention-predictor

pip install -r requirements.txt

streamlit run app_churn.py
```

## Author

Ashutosh Dixit

GitHub:
https://github.com/hackerAshutosh-56
