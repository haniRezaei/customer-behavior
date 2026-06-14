
# Customer Subscription Prediction and Customer Analytics

## Project Overview

This project focuses on understanding customer purchasing behavior and predicting customer subscription decisions using a combination of SQL analytics, Machine Learning, and Power BI visualization.

The objective is to help businesses identify customers who are most likely to subscribe to a membership program and support data-driven marketing decisions. Instead of sending promotional campaigns to every customer, the company can focus its efforts on customers with a higher probability of subscription, improving marketing efficiency and reducing unnecessary costs.

The project covers the complete analytics workflow, including data exploration, business intelligence reporting, customer segmentation, predictive modeling, and actionable business recommendations.

---

## Business Problem

Customer subscription programs are an important source of recurring revenue and customer retention. However, marketing resources are often limited, and targeting every customer equally can be expensive and inefficient.

The main business question addressed in this project is:

**Can we predict which customers are likely to subscribe to a membership program based on their demographic information and purchasing behavior?**

By answering this question, companies can:

* Increase subscription conversion rates
* Improve customer retention
* Optimize marketing budgets
* Personalize promotional campaigns
* Generate higher long-term revenue

---

## Dataset

The dataset contains information about approximately 3,900 customers and includes customer demographics, purchasing behavior, shopping preferences, and subscription status.

### Key Features

* Age
* Gender
* Category Purchased
* Item Purchased
* Purchase Amount
* Previous Purchases
* Review Rating
* Shipping Type
* Payment Method
* Discount Usage
* Promo Code Usage
* Frequency of Purchases
* Subscription Status (Target Variable)

### Target Variable

**Subscription Status**

* Yes = 1
* No = 0

This is a binary classification problem.

---

## Project Components

### 1. SQL Business Analysis

SQL was used to answer important business questions and generate customer insights.

Examples of analyses performed include:

* Revenue comparison between male and female customers
* Identification of high-spending customers using discounts
* Top-rated products based on customer reviews
* Comparison of spending across shipping methods
* Revenue comparison between subscribers and non-subscribers
* Product discount effectiveness analysis
* Customer segmentation (New, Returning, Loyal)
* Top-performing products within each category
* Subscription behavior of repeat customers
* Revenue contribution by age groups

These analyses provide valuable insights into customer behavior and support strategic business decisions.

---

### 2. Exploratory Data Analysis (EDA)

A comprehensive exploratory analysis was performed to understand customer behavior and data quality.

The analysis included:

* Missing value analysis
* Distribution analysis
* KDE plots
* Boxplots
* Correlation analysis
* Target class distribution analysis

Several customer behavior patterns were identified during this stage, helping guide feature engineering and model development.

---

### 3. Feature Engineering

To improve predictive performance, additional business-oriented features were created.

Examples include:

#### Spend Per Purchase

Measures the average spending behavior of customers.

#### Promo Engagement

Identifies customers who actively use discounts and promotional codes.

#### Customer Loyalty Indicator

Classifies customers based on purchasing history.

#### Satisfaction Score

Combines review ratings and purchasing frequency to estimate customer satisfaction.

#### High Spender Flag

Identifies customers who spend above the median purchase amount.

These engineered features helped capture customer behavior more effectively than raw variables alone.

---

### 4. Data Preparation

Several preprocessing steps were performed before model training.

#### Missing Value Treatment

Missing review ratings were imputed using category-level median values.

#### Categorical Encoding

Categorical variables were converted into numerical representations using Label Encoding.

#### Feature Scaling

Standardization was applied to numerical features to ensure consistent feature scales.

#### Class Imbalance Handling

The target variable showed moderate imbalance. To address this issue, the SMOTE algorithm was used to generate synthetic samples for the minority class.

---

### 5. Machine Learning Models

Multiple classification algorithms were trained and compared.

Models evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* K-Nearest Neighbors (KNN)
* Naive Bayes
* XGBoost

Hyperparameter tuning was performed using GridSearchCV and Stratified K-Fold Cross Validation.

---

## Evaluation Metrics

Because this is a customer subscription prediction problem, multiple evaluation metrics were used:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

ROC-AUC was selected as the primary evaluation metric because it provides a robust assessment for imbalanced classification problems.

---

## Model Performance

Among all evaluated models, XGBoost achieved the best overall performance.

| Model               | Test Accuracy | ROC-AUC |
| ------------------- | ------------- | ------- |
| XGBoost             | 86.5%         | 0.916   |
| Random Forest       | 86.4%         | 0.911   |
| Logistic Regression | 86.4%         | 0.905   |
| KNN                 | 86.5%         | 0.904   |
| Naive Bayes         | 86.4%         | 0.903   |
| Decision Tree       | 85.5%         | 0.873   |

### Key Findings

* XGBoost delivered the strongest predictive performance.
* Customer purchasing behavior contains useful signals for subscription prediction.
* No single feature dominates prediction; customer decisions are influenced by multiple behavioral factors.
* Loyalty-related variables and purchasing behavior contribute significantly to subscription likelihood.

---

## Power BI Dashboard

An interactive Power BI dashboard was developed to communicate business insights visually.

Dashboard components include:

* Customer demographics overview
* Revenue analysis
* Subscription analysis
* Product performance analysis
* Customer segmentation
* Purchase behavior trends
* Interactive filtering and drill-down capabilities

The dashboard enables business users to explore customer behavior without requiring technical knowledge.

---

## Business Recommendations

Based on the results of this project, the company should consider implementing a data-driven subscription marketing strategy.

Instead of targeting every customer with the same promotional campaigns, customers should be ranked according to their predicted subscription probability.

Recommended actions:

* Prioritize marketing efforts toward high-probability customers.
* Offer personalized subscription promotions.
* Focus retention campaigns on loyal and repeat customers.
* Increase engagement with customers who frequently interact with discounts and promotional offers.
* Continuously retrain the model as new customer data becomes available.

These actions can help reduce marketing costs while increasing subscription conversion rates and long-term customer value.

---

## Technologies Used

### Data Analysis

* Python
* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn
* Power BI

### Machine Learning

* Scikit-Learn
* XGBoost
* Imbalanced-Learn (SMOTE)

### Database

* SQL

### Model Selection

* GridSearchCV
* Stratified K-Fold Cross Validation

---

## Project Outcome

This project demonstrates a complete end-to-end data analytics workflow, combining SQL, Machine Learning, and Business Intelligence to solve a real-world business problem.

The final solution provides both predictive capabilities and actionable business insights, enabling organizations to improve customer targeting, increase subscription rates, and make more informed marketing decisions.
