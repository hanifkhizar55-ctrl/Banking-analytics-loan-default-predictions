# 🏦 Banking Analytics & Loan Default Prediction

 

### SQL | Python | Machine Learning | Data Visualization

 

**Author:** Khizar Hanif

 

## 📌 Project Overview

 

This project demonstrates an end-to-end banking analytics and machine learning workflow using SQL and Python.

 

The objective is to analyze banking customer information, explore loan repayment patterns, identify factors associated with loan defaults, and compare machine learning algorithms for predicting loan default outcomes.

 

The project uses a synthetic banking dataset containing:

 

- 5,000 customers

- 5,703 loans

- 34,218 payment records

 

The analysis combines relational SQL databases, exploratory data analysis, data visualization, and predictive modeling.

 

---

 

## 🎯 Business Problem

 

Financial institutions manage large loan portfolios containing customers with different financial characteristics and repayment behaviors.

 

Understanding loan default patterns can support exploratory risk analysis and portfolio monitoring.

 

This project investigates:

 

1. How do credit scores relate to loan default rates?

2. Which loan categories have the highest default rates?

3. How do loan amounts and interest rates vary?

4. What patterns exist in customer repayment behavior?

5. Can machine learning models distinguish defaulted loans from non-defaulted loans?

 

---

 

## 🛠️ Technologies Used

 

| Technology | Purpose |

|---|---|

| Python | Data analysis and machine learning |

| SQL | Data extraction and analysis |

| SQLite | Relational database management |

| Pandas | Data manipulation and cleaning |

| NumPy | Numerical computing |

| Matplotlib | Data visualization |

| Seaborn | Statistical visualization |

| Scikit-learn | Machine learning |

| Google Colab | Development environment |

| GitHub | Project documentation and version control |

 

---

 

## 📊 Dataset Description

 

The project uses three connected synthetic datasets.

 

### 1. Customers

 

Contains customer information, including:

 

- Customer ID

- Age

- Annual income

- Credit score

- Employment years

- State

 

### 2. Loans

 

Contains loan information, including:

 

- Loan ID

- Customer ID

- Loan type

- Loan amount

- Interest rate

- Loan term

- Origination date

- Default indicator

 

### 3. Payments

 

Contains payment information, including:

 

- Payment ID

- Loan ID

- Payment number

- Payment amount

- Payment status

- Days late

 

### Database Relationships

 

The datasets are connected using primary and foreign keys.

 

- Customers → Loans: One-to-many relationship

- Loans → Payments: One-to-many relationship

 

These relationships allow SQL JOIN operations across multiple tables.

 

**Note:** All data is synthetic and does not represent actual banking customers or financial institutions.

 

---

 

## 🔄 Project Workflow

 

### 1. Data Import and Exploration

 

- Imported three CSV datasets using Pandas.

- Examined dataset dimensions.

- Reviewed column names and data types.

- Inspected sample records.

 

### 2. Data Cleaning and Validation

 

- Checked missing values.

- Identified duplicate records.

- Validated customer information.

- Validated loan amounts and interest rates.

- Verified customer-loan relationships.

- Verified loan-payment relationships.

 

The synthetic datasets passed the implemented data-quality checks without requiring record removal.

 

### 3. SQL Database Creation

 

Created a SQLite relational database containing three tables:

 

- customers

- loans

- payments

 

Implemented primary keys, foreign keys, and relational integrity checks.

 

### 4. SQL Banking Analysis

 

Used SQL queries to analyze:

 

- Customer income

- Loan amounts

- Interest rates

- Loan default rates

- Customer demographics

- Credit score categories

- Payment behavior

 

SQL techniques included:

 

- SELECT

- INNER JOIN

- LEFT JOIN

- GROUP BY

- ORDER BY

- HAVING

- CASE WHEN

- COUNT()

- AVG()

- SUM()

 

### 5. Data Visualization

 

Created six visualizations using Matplotlib and Seaborn:

 

1. Average customer income by state

2. Loan default rate by credit score category

3. Average loan amount by state

4. Loan default rate by loan type

5. Late payment rate by loan type

6. Loan distribution by type

 

### 6. Machine Learning

 

Developed two classification models:

 

- Logistic Regression

- Random Forest Classifier

 

The models used customer and loan characteristics to predict loan default outcomes.

 

A customer-level training and testing split was implemented to prevent customers from appearing in both datasets.

 

Class weighting was used to address class imbalance.

 

---

 

## 📈 Key Banking Findings

 

### Loan Portfolio Overview

 

| Metric | Result |

|---|---:|

| Total Customers | 5,000 |

| Total Loans | 5,703 |

| Total Payments | 34,218 |

| Average Annual Income | $93,411.58 |

| Average Loan Amount | $26,472.40 |

| Average Credit Score | 651.83 |

| Total Loan Defaults | 496 |

| Loan Default Rate | 8.70% |

 

### Loan Distribution

 

| Loan Type | Total Loans | Average Loan Amount |

|---|---:|---:|

| Personal | 1,478 | $26,265.78 |

| Home Improvement | 1,428 | $26,390.62 |

| Auto | 1,418 | $26,596.99 |

| Education | 1,379 | $26,650.43 |

 

### Key Observations

 

- Personal loans represented the largest loan category.

- Education loans had the highest average loan amount.

- Personal loans had the highest average interest rate at 16.22%.

- The overall loan default rate was 8.70%.

- The relatively low default rate created an imbalanced classification problem.

 

---

 

## 🤖 Machine Learning Model Performance

 

Two classification algorithms were compared against a baseline classifier.

 

### Model Comparison

 

| Metric | Logistic Regression | Random Forest | Baseline |

|---|---:|---:|---:|

| Accuracy | 65.68% | 82.93% | 90.24% |

| Precision | 18.81% | 26.14% | 0.00% |

| Recall | 75.89% | 41.07% | 0.00% |

| F1 Score | 0.3014 | 0.3194 | 0.0000 |

| ROC-AUC | 0.7691 | 0.7634 | 0.5000 |

 

### Logistic Regression

 

Logistic Regression achieved:

 

- ROC-AUC: 0.7691

- Recall: 75.89%

- Accuracy: 65.68%

 

The model identified approximately 76% of actual defaults in the test dataset.

 

However, its relatively low precision indicated a substantial number of false-positive predictions.

 

### Random Forest

 

Random Forest achieved:

 

- Accuracy: 82.93%

- Precision: 26.14%

- F1 Score: 0.3194

- ROC-AUC: 0.7634

 

Random Forest demonstrated higher accuracy, precision, and F1-score than Logistic Regression.

 

However, it identified a smaller percentage of actual defaults.

 

### Baseline Model

 

The baseline achieved 90.24% accuracy but identified no defaults.

 

This illustrates why accuracy alone can be misleading when evaluating imbalanced classification datasets.

 

### Model Comparison Conclusion

 

Logistic Regression achieved the highest observed ROC-AUC and recall.

 

Random Forest achieved higher precision, accuracy, and F1-score.

 

For an educational analysis prioritizing default detection, Logistic Regression demonstrated stronger recall.

 

However, the difference in ROC-AUC was small, and further validation would be necessary before selecting a model for practical use.

 

---

 

## 💡 Business Recommendations

 

Based on the exploratory analysis, potential areas for further investigation include:

 

### 1. Loan Portfolio Monitoring

 

Develop dashboards to monitor:

 

- Loan volumes

- Default rates

- Loan categories

- Credit score distributions

- Interest rates

 

### 2. Repayment Behavior Analysis

 

Use SQL to investigate:

 

- Late payment frequency

- Average days late

- Repayment patterns by loan category

 

### 3. Model Evaluation

 

Compare classification models using multiple evaluation metrics rather than accuracy alone.

 

### 4. Future Model Improvements

 

Potential improvements include:

 

- Group-based cross-validation

- Hyperparameter tuning

- Classification threshold optimization

- Probability calibration

- Additional predictive variables

- Model explainability

- Fairness assessments

 

---

 

## ⚠️ Project Limitations

 

This project uses synthetic banking data.

 

Important limitations include:

 

1. The dataset does not represent actual banking customers.

2. Loan default outcomes were artificially generated.

3. Models were evaluated using a single held-out test split.

4. Predictive performance may not generalize to real banking data.

5. Additional validation would be required before practical implementation.

6. The models have not been assessed for real-world fairness, regulatory compliance, or deployment readiness.

 

**These models are educational demonstrations and should not be used for actual lending or credit decisions.**

 

---

 

## ▶️ How to Run the Project

 

1. Download the Jupyter Notebook from this repository.

2. Download the three synthetic CSV datasets.

3. Open the notebook in Google Colab.

4. Upload the CSV files to the Colab environment.

5. Run the notebook cells sequentially.

6. Review the SQL analysis, visualizations, and machine learning results.

 

### Required Python Libraries

 

```python

import pandas as pd

import numpy as np

import sqlite3

import matplotlib.pyplot as plt

import seaborn as sns

import sklearn

```

 

---

 

## 🚀 Future Improvements

 

Future development could include:

 

- Additional SQL queries

- Interactive dashboards

- More advanced classification models

- Cross-validation

- Feature importance analysis

- Classification threshold tuning

- More representative datasets

 

---

 

## 👨‍💻 Author

 

**Khizar Hanif**

 

Aspiring Data Scientist | Insurance Claims Professional

 

Interested in applying Python, SQL, machine learning, and data analytics to solve business problems.

 

---

 

## 📌 Disclaimer

 

This project was developed for educational and portfolio purposes using synthetic data.

 

It does not contain actual banking customer information and is not intended for production credit-risk assessment or lending decisions.
