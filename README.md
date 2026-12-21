# Week 4: Improve and Present

Improving the winning Week 3 **Logistic Regression** model on the **Breast Cancer Wisconsin Dataset** (569 rows, 30 features) through `GridSearchCV` hyperparameter tuning and domain-inspired feature engineering, visualizing standardized feature coefficients, and presenting a one-page non-technical manager summary.

## Summary of Approach
- **Baseline (Week 3):** Logistic Regression (`98.25%` Accuracy, `97.62%` Malignant Recall, `98.61%` F1-Score, `0.9954` ROC-AUC, 2 errors out of 114).
- **Improvement 1:** 5-fold `GridSearchCV` optimizing `C`, `penalty`, and `solver` for `F1-Score`.
- **Improvement 2:** Engineered 3 tumor irregularity & interaction features (`radius_ratio_worst_mean`, `area_ratio_worst_mean`, `compactness_x_concavity`).
- **Stakeholder Communication:** One-page executive summary covering the problem, data, model performance, real-world clinical risks, and limitations.

## Visualizations
![Before vs. After Performance Comparison](week4_before_after_comparison.png)
![Top 12 Feature Coefficients](week4_feature_importance.png)

## Repository Contents
- `week4_improve_and_present.ipynb` — Runnable Google Colab notebook
- `Week4_Report_Vaibhav_Pratap_Singh.pdf` — Final 4-page submitted report with embedded charts & code
- `week4_before_after_comparison.png` — Before vs. after metric comparison chart
- `week4_feature_importance.png` — Top 12 standardized feature coefficients plot

## Google Colab Notebook
- [Open Week 4 Notebook in Colab](https://colab.research.google.com/drive/1t_S6H4r0ID59xBEMTfABoC4j-tukP4yJ?usp=sharing)
