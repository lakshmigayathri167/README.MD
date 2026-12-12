# Portuguese Bank Marketing Classification

## 1. Project Overview

This project uses Machine Learning classification techniques to predict whether a bank customer will subscribe to a term deposit based on customer information and previous marketing campaign details.

The main goal is to identify potential customers who are more likely to subscribe, helping banks improve their marketing campaigns.

## 2. Problem Statement

Banks conduct marketing campaigns to encourage customers to subscribe to term deposits. However, not every customer responds positively.

This project builds classification models to predict whether a customer will subscribe (`yes`) or not subscribe (`no`).

## 3. Dataset

- Dataset: Portuguese Bank Marketing
- Number of records: 45,211
- Original input features: 15
- Target variable: `y`
- Target classes: `yes` and `no`

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Jupyter Notebook
- Git and GitHub

## 5. Project Workflow

1. Data loading and understanding
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Data visualization
5. Outlier analysis
6. Encoding categorical variables
7. Feature scaling and transformation
8. Train-test splitting
9. Handling class imbalance using SMOTE
10. Building classification models
11. Model evaluation
12. Threshold tuning
13. Feature importance analysis
14. Model comparison
15. Saving and testing the final model

## 6. Machine Learning Algorithms

The following models were implemented:

- Logistic Regression
- Decision Tree
- Gradient Boosting
- Random Forest
- Random Forest with SMOTE
- XGBoost

## 7. Model Performance

The models were evaluated using accuracy, precision, recall, and F1 score for the positive class (`yes`).

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 75.48% | 26.62% | 62.38% | 37.32% |
| Decision Tree | 79.61% | 30.07% | 56.05% | 39.14% |
| Gradient Boosting | 89.43% | 65.94% | 19.94% | 30.62% |
| Random Forest | 89.34% | 63.58% | 20.79% | 31.34% |
| Random Forest + SMOTE | 88.43% | 50.94% | 30.81% | 38.40% |
| XGBoost (Threshold 0.4) | 85.51% | 40.34% | 49.72% | 44.54% |

## 8. Best Model

XGBoost with a classification threshold of 0.4 achieved the highest F1 score for the `yes` class among the tested configurations.

- Accuracy: 85.51%
- Precision: 40.34%
- Recall: 49.72%
- F1 Score: 44.54%

The threshold was adjusted to improve the balance between precision and recall.

## 9. Model Saving

The trained model and supporting preprocessing components were saved using Joblib.

File: `bank_marketing_model.pkl`

## 10. Conclusion

This project demonstrates an end-to-end Machine Learning classification workflow for predicting bank term deposit subscriptions.

Multiple classification algorithms were implemented and evaluated. XGBoost with a threshold of 0.4 achieved the best F1 score among the tested models.

The project highlights the importance of exploratory data analysis, preprocessing, handling imbalanced data, model evaluation, and threshold tuning.

## 11. Author

Created as a Machine Learning Classification Project.