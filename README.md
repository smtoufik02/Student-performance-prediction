# Student Performance Index Prediction Using Study & Lifestyle Factors

**Name:** S.M. Toufik Kamal | **ID:** 22204068 | **Course:** MIS444, Predictive Analytics in Business

## Project Overview
This project predicts a student's `PerformanceIndex` from study hours, previous marks, practice papers, sleeping hours and extracurricular participation.

## Dataset
- Source: [Multiple Linear Regression Sample Data (Kaggle)](https://www.kaggle.com/datasets/rutultrivedi/multiple-linear-regression-sample-dataset)
- Records: 10,000 (9,873 after removing 127 duplicates)
- Columns: 6, with no missing values
- Target variable: `PerformanceIndex`
- Problem type: Regression
- Train-test split: 80:20

## Methodology
- Data cleaning and outlier check (IQR method)
- Encoding and feature scaling
- Exploratory data analysis
- Feature selection using Recursive Feature Elimination (all 5 features kept)
- Model training with five-fold cross-validation
- Hyperparameter tuning using GridSearchCV
- Model evaluation

## Model Performance (before tuning)
| Model | CV R² | Test R² |
|---|---:|---:|
| Linear Regression | 0.9887 | 0.9883 |
| Ridge Regression | 0.9887 | 0.9883 |
| Lasso Regression | 0.9886 | 0.9882 |
| Random Forest | 0.9851 | 0.9850 |
| SVR | 0.9843 | 0.9849 |
| Decision Tree | 0.9750 | 0.9760 |

## Test R² After Tuning
| Model | Test R² |
|---|---:|
| Linear Regression (no tuning) | 0.9883 |
| Ridge | 0.9883 |
| Lasso | 0.9883 |
| SVR | 0.9881 |
| Random Forest | 0.9863 |
| Decision Tree | 0.9838 |

## Best Models: Linear and Ridge Regression
| Metric | Result |
|---|---:|
| MAE | 1.63 |
| MAPE | 3.44% |
| MSE | 4.25 |
| RMSE | 2.06 |
| R² | 0.9883 |

## Business Insights
- Previous marks are the strongest predictor, followed by study hours.
- Sleep, practice papers and extracurricular participation have small positive effects.
- Predictions could help a coaching centre identify students who need extra support.

## How to Run
1. Download the notebook (`22204068_S.M_Toufik_Kamal.ipynb`) and dataset (`22204068_S.M_Toufik_Kamal_data.csv`).
2. Open the notebook in Google Colab.
3. Upload the CSV file.
4. Select Runtime > Run all.

## Limitations
This is sample data and does not include attendance, exam stress or teaching quality. Predictions should support teachers' judgment, not replace it.

## AI Usage
AI tools were used in this project, including drafting this README. See the disclosure section in the notebook.
