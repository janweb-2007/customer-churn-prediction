# Customer Churn Prediction

This is my first machine learning project. I used the Telco Customer Churn dataset from Kaggle to predict which customers are likely to leave a telecom company.

The dataset has 7043 customers and 21 columns, like contract type, tenure, monthly charges and internet service.

## What I did

- Cleaned the data. TotalCharges was stored as text, so I converted it to numbers and removed 11 rows with blank values.
- Dropped customerID and converted Yes/No and text columns to numbers.
- Made charts to see what makes customers leave.
- Split the data into 80% training and 20% testing.
- Trained Logistic Regression and Random Forest and compared them.
- Tried class_weight="balanced" because only about 26% of customers actually left.

## Results

Logistic Regression got 80.5% accuracy but caught only 58% of the customers who left.

Random Forest got 78.7% accuracy and caught 51% of them.

Balanced Logistic Regression got 72.6% accuracy but caught 80% of the customers who left.

I picked the balanced model as the best for this problem. A company would rather catch more customers who are about to leave, even if some alerts are wrong.

## What I found

- Customers on month-to-month contracts leave much more than one or two year contracts.
- New customers with low tenure leave the most.
- Fiber optic and electronic check customers leave more often.
- Tenure, monthly charges and total charges were the strongest signals for the model.

## Tools used

Python, pandas, scikit-learn, seaborn, matplotlib, Jupyter Notebook

## How to run

Download the dataset and the notebook, put them in the same folder, open churn_prediction.ipynb in Jupyter and run all the cells.

## What I want to improve

Try more models like XGBoost, tune the settings, and build a small web app where you can enter a customer's details and get a prediction.
