# Data Cleanser Project

##  Project Overview

The Data Cleanser Project focuses on Data Preprocessing and Feature Engineering techniques for handling missing values and outliers in healthcare patient records. The goal is to clean and prepare the dataset for machine learning applications by applying multiple imputation and outlier treatment methods.

---

##  Objective

The objective of this project is to:

- Identify and analyze missing values.
- Apply multiple missing value imputation techniques.
- Detect and handle outliers using various statistical methods.
- Compare dataset quality before and after preprocessing.
- Generate a machine-learning-ready dataset.

---

##  Dataset Description

The dataset contains healthcare patient records with the following features:

| Feature | Description |
|----------|-------------|
| patient_id | Unique patient identifier |
| age | Age of patient |
| gender | Male/Female |
| region | Patient region (North, South, East, West) |
| bmi | Body Mass Index |
| blood_pressure | Systolic Blood Pressure |
| cholesterol | Cholesterol Level |
| glucose | Glucose Level |
| disease_risk | Target Variable (0 = Low Risk, 1 = High Risk) |

The dataset intentionally contains:

- Missing Values
- Extreme Outliers

---

#  Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- SciPy

---

# Part A: Missing Value Handling

## 1. Missing Value Analysis

Performed:

- Missing value count
- Missing value percentage
- Missing value heatmap visualization

### Visualization

- Missing Values Heatmap

---

## 2. Imputation Techniques Applied

### A. Simple Imputer (Mean)

Used for:

- Age
- BMI
- Cholesterol
- Glucose

### B. Simple Imputer (Most Frequent)

Used for:

- Gender
- Region

### C. Missing Indicator

Created a binary feature indicating whether BMI was originally missing.

### D. Random Sample Imputation

Randomly filled missing BMI values using existing observations.

### E. KNN Imputer

Applied K-Nearest Neighbors imputation using:

- Age
- BMI
- Blood Pressure
- Cholesterol
- Glucose

### F. MICE Imputer

Applied Iterative Imputer (MICE) for multivariate missing value estimation.

---

# Part B: Outlier Detection and Treatment

## Outlier Detection Methods

### 1. Z-Score Method

Used to detect extreme values in:

- Cholesterol
- Glucose

### 2. IQR Method

Used for:

- BMI Outlier Detection

### 3. Percentile Method

Applied:

- 1st Percentile
- 99th Percentile

for extreme value capping.

### 4. Winsorization

Extreme values were capped instead of removed to preserve dataset size.

---

#  Visualizations

The following visualizations were generated:

- Missing Values Heatmap
- Boxplot Before Outlier Treatment
- Boxplot After Outlier Treatment

These plots help compare dataset quality before and after cleaning.

---

# Results

## Missing Value Handling

Successfully handled all missing values using:

- Mean Imputation
- Most Frequent Imputation
- Random Sample Imputation
- KNN Imputer
- MICE Imputer

## Outlier Treatment

Successfully detected and treated outliers using:

- Z-Score
- IQR
- Percentile Method
- Winsorization

---

# Final Dataset

The final cleaned dataset contains:

 No Missing Values

 Outliers Treated

 Improved Data Quality

 Ready for Machine Learning Applications

---

# Conclusion

This project demonstrates the practical implementation of Data Cleaning techniques in healthcare data. Various imputation and outlier treatment methods were applied and compared to improve data quality and reliability. The cleaned dataset can now be effectively used for machine learning models and predictive analytics.

---

# Future Improvements

- Feature Scaling
- Feature Selection
- Model Building
- Hyperparameter Tuning
- Automated Data Quality Monitoring

---

## Author

Yagna Patel

Data Analytics & Machine Learning Project
# Data Cleanser Project

