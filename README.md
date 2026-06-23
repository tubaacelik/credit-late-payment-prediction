# Credit Late Payment Prediction

This project predicts whether a credit card customer is likely to default in the next month using machine learning models.

## Project Goal

The goal of this project is to support early credit risk detection by identifying customers who may delay or miss their next payment.

## Dataset

The project uses the UCI Credit Card Default dataset.  
The target variable is:

`default.payment.next.month`

- `0`: Non-default customer
- `1`: Default customer

## Models Tested

The following models were compared:

- Naive Baseline
- Rule-Based Baseline
- Logistic Regression
- Logistic Regression with Threshold 0.30
- Balanced Logistic Regression
- Decision Tree
- Random Forest

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Final Model

Random Forest was selected as the final model because it achieved the best F1-score and provided a strong balance between precision and recall.

In a credit risk problem, recall is especially important because missing truly risky customers can lead to financial losses.

## Business Use Case

The model can help banks identify risky customers earlier and take actions such as:

- payment reminders,
- credit limit review,
- proactive customer support,
- restructuring offers,
- closer monitoring before the next billing cycle.

## Project Structure

```text
credit-late-payment-prediction/
│
├── data/
│   └── UCI_Credit_Card.csv
│
├── notebooks/
│   └── 01_credit_late_payment_model.ipynb
│
├── outputs/
│   ├── model_comparison_results.csv
│   └── feature_importance.csv
│
└── README.md