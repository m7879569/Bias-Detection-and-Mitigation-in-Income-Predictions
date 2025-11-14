Bias Detection in the UCI Adult Income Dataset
Overview

This project analyzes the UCI Adult Income dataset to identify potential bias related to gender and race in predicting income. The notebook includes data preprocessing, visualizations, statistical tests, fairness metrics, and a bias-mitigation technique using reweighing.

Key Findings

Males and certain racial groups were significantly more likely to earn >$50K.

Chi-Squared tests confirmed disparities were statistically significant (p < 0.05).

Fairness metrics (DIR, DPD) showed gaps between advantaged and disadvantaged groups.

Bias Mitigation

Applied reweighing to adjust group weights before training Logistic Regression.

Improved fairness for gender; moderate improvement for race.

Minimal impact on model accuracy and AUC.

How to Run

Open the .ipynb file in Jupyter or Google Colab.

Upload the cf_adult_income.xls dataset.

Run all cells in order.

References

Bisong, E. (2019). Building machine learning and deep learning models on Google Cloud Platform. Apress.
Mercer, A., Deane, C., & McGeeney, K. (2016). Why 2016 election polls missed their mark. Pew Research Center.
