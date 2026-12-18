# Glassdoor Salary Prediction Using Machine Learning

## Project Overview

This project aims to predict estimated annual salaries using historical Glassdoor job postings based on job roles, seniority, geographical locations, technical skills and company characteristics.

The project demonstrates an end-to-end machine learning workflow, including data cleaning, exploratory data analysis, hypothesis testing, feature engineering, preprocessing, model evaluation and explainability.

## Business Objectives

- Support salary benchmarking and compensation planning.
- Assist organizations in recruitment budgeting.
- Help job seekers understand salary expectations.
- Identify important factors associated with salary variations.

## Key Findings

- Data Scientist and Machine Learning-related roles generally offer higher salaries than Data Analyst roles.
- Senior and executive positions generally receive higher compensation.
- Python and Machine Learning skills show positive associations with salary in exploratory analysis.
- Company rating has a weak linear relationship with salary.

## Machine Learning Models

- Ridge Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Model Evaluation

Company-based data splitting and five-fold GroupKFold cross-validation were implemented to reduce company-level information leakage.

| Model | CV RMSE | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|---:|
| Ridge Regression | 27.0401 | 19.1618 | 24.6818 | 0.4176 |
| Random Forest | 27.9717 | 19.2062 | 25.5639 | 0.3753 |
| Gradient Boosting | 27.1653 | 18.8412 | 25.1953 | 0.3932 |

Salary error metrics are expressed in thousands of USD.

## Final Prediction Model

Ridge Regression was selected as the final prediction model due to its competitive predictive performance, simplicity and interpretability. Hyperparameter tuning improved its test RMSE by 10.27%.

## Model Explainability

Ridge Regression coefficient analysis was implemented to understand the direction and magnitude of feature contributions to salary predictions. Positive coefficients are associated with higher predicted salaries, while negative coefficients are associated with lower predicted salaries, holding other features constant.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Google Colab

## Project Limitations

- Relatively small dataset.
- Historical salary information.
- Limited information about education and professional experience.
- Variation in prediction performance across cross-validation folds.
- Limited generalizability to current job markets.

## Future Improvements

Collect larger and more recent datasets, incorporate additional salary-related features, improve model performance and develop an interactive salary prediction application.

## Author

Devika Prasad
