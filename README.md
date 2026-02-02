Enterprise 360: Multi-Domain Business Intelligence Suite

Project Overview
This project demonstrates an integrated approach to data science by solving three distinct business problems using a single unified pipeline. By leveraging classification, regression, and exploratory data analysis (EDA), the suite provides actionable insights for customer retention, real estate valuation, and regional sales management.

1. Pillar One: Customer Retention (Classification)
Goal: Predict high-risk customers likely to churn.

Dataset: customer_churn.csv

Model: Random Forest Classifier.

Performance: 96% Accuracy.

Impact: Identifies "at-risk" customers based on tenure and contract type, allowing for proactive retention campaigns.

2. Pillar Two: Asset Valuation (Regression)
Goal: Determine the fair market value of residential properties.

Dataset: house_prices.csv

Model: Random Forest Regressor.

Performance: 0.97 R² Score.

Impact: Automates property appraisal by analyzing area, age, and location dynamics.

3. Pillar Three: Revenue Analytics (EDA)
Goal: Optimize regional sales strategies.

Dataset: sales_data.csv

Techniques: Time-series aggregation and regional performance mapping.

Key Finding: The North Region contributes over 3.9M in revenue, primarily driven by Laptop and Phone sales.

Project Architecture
The project follows a modular architecture designed for scalability:

Data Ingestion: Automated loading of disparate CSV sources.

Feature Engineering: Label encoding for categorical variables and feature scaling.

Modeling: Parallel execution of Classification (Random Forest) and Regression (Random Forest).

Reporting: Generation of performance metrics and visualization of feature importance.

Tech Stack
Language: Python 3.x

Libraries: * Pandas & NumPy (Data Manipulation)

Scikit-Learn (Machine Learning)

Matplotlib & Seaborn (Visualizations)

Environment: Jupyter Notebook / .ipynb

Key Insights & Results
Churn Drivers: Tenure and Monthly Charges were the most significant predictors of customer loss.

Property Drivers: Square footage (Area) and Location proximity were the dominant factors in price variance.

Sales Trends: Sales data revealed high seasonality in consumer electronics across the South and North regions.