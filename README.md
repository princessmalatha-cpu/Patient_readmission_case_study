# Patient_readmission_case_study
# Hospital Readmission Prediction

## Project Overview
This project predicts whether a patient will be readmitted to hospital using demographic and clinical data. The goal is to help hospitals identify high-risk patients early so they can provide follow-up care and reduce avoidable readmissions.

## Dataset
- 3000 patient records
- Target variable: Readmitted (Yes / No)
- Features: Age, Gender, Blood Pressure, Blood Sugar Levels, Length of Stay, Number of Diagnoses, Previous Admissions, Admission Type

## Methods
1. **Data Cleaning and EDA:** Checked for missing values, duplicates, and class imbalance. Visualised readmission rates by age, length of stay, and clinical factors.
2. **Data Splitting and Balancing:** Split data into 70% train / 30% test with stratification. Applied SMOTE to the training set to balance the classes.
3. **Baseline Model:** Random Forest Classifier with default threshold of 0.5.
4. **Model Improvement:** Threshold tuning and Random Forest with class_weight='balanced_subsample'.
5. **Model Comparison:** Compared Random Forest vs Logistic Regression.
6. **Feature Importance:** Analysed which factors drive readmission.


| Threshold Tuned Random Forest (Threshold 0.25) | 0.76 | 0.29 | 0.40 | 42 |
|

## Tools Used
- Python, Pandas, Scikit-learn, Matplotlib
- Databricks
