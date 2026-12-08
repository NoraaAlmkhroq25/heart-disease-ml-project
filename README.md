# Heart-Disease-ML-Project

Supervised machine learning binary classification project evaluating clinical biomarkers for early cardiovascular diagnosis using the **UCI Cleveland Heart Disease Dataset**.

## Team Members
- Nora Ali Almakhroq
- Joori Mohammed Al-Bishi
- Dalia Saeed Frag

## Dataset Overview
- **Source:** UCI Machine Learning Repository / Kaggle (Cleveland Heart Disease)
- **Instances:** 303 patient diagnostic records (0% missing values post-cleaning)
- **Features:** 13 clinical predictors across demographics, symptoms, blood/vitals, and diagnostic biomarkers (`cp`, `thalach`, `oldpeak`)
- **Target:** Binary classification (`1` = Heart Disease, `0` = Healthy)

## Methodology & Pipeline
1. **Data Cleaning:** Verified 303 complete diagnostic records with 0% missing values.
2. **Train/Test Split:** Split dataset into 80% training (242 samples) and 20% testing (61 samples).
3. **Feature Scaling:** Applied `StandardScaler` fitted strictly on training data before transforming test data to prevent data leakage.
4. **Model Training:** Trained and compared Random Forest, Logistic Regression, and Decision Tree classifiers.

## Results Summary
| Model | Accuracy | F1-Score |
| :--- | :---: | :---: |
| Random Forest (100 Estimators) | 86.9% | 0.88 |
| Logistic Regression (L2 Regularized) | 85.2% | 0.86 |
| Single Decision Tree Classifier | 78.7% | 0.79 |