# Customer Purchase Prediction

## Project Overview
This project uses Machine Learning classification algorithms to predict whether a customer is likely to purchase a product based on their age and estimated salary.

The objective is to compare different classification models and identify the one that performs best in predicting customer purchase behaviour.

## Dataset
- **Dataset:** Social_Network_Ads.csv
- **Features:** Age, Estimated Salary
- **Target:** Purchased (0 or 1)
- **Records after duplicate removal:** 367

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology
1. Data loading and exploration.
2. Data cleaning and duplicate removal.
3. Feature selection and preprocessing.
4. Stratified train-test splitting (80:20).
5. Feature scaling where required.
6. Model training and evaluation.
7. Cross-validation and performance comparison.

## Models Implemented
The following classification algorithms were evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest

## Model Performance

| Model | Accuracy | F1-Score |
|---|---:|---:|
| Logistic Regression | 90.54% | 86.27% |
| KNN | 93.24% | 90.91% |
| SVM | 94.59% | 92.86% |
| Decision Tree | 86.49% | 81.48% |
| Random Forest | 91.89% | 88.89% |

## Best Performing Model
Support Vector Machine (SVM) achieved the best overall performance among the evaluated models.

- **Accuracy:** 94.59%
- **Precision:** 92.86%
- **Recall:** 92.86%
- **F1-Score:** 92.86%
- **Cross-Validation F1-Score:** 86.45%

## Conclusion
The project demonstrates how different classification algorithms can be applied to customer purchase prediction. Among the models evaluated, SVM produced the strongest results based on the selected evaluation metrics.

## Disclaimer
This project is intended for educational purposes. Predictions should be interpreted within the limitations of the dataset, particularly for salaries outside its original range.
