# Exploratory Data Analysis (EDA) – Student Performance Dataset

This repository contains the Google Colab notebook and dataset used for performing Exploratory Data Analysis on 5,000 student records.

## Files Included
- `eda_student_performance.ipynb` — Complete Python notebook (data loading, descriptive statistics, histograms, box plots, scatter plots, correlation matrix, and IQR outlier detection).
- `Student_Performance_Dataset.csv` — Dataset containing 5,000 rows and 16 features.

## Key Findings
- `Math_Score` has a moderate positive linear correlation with `Final_Percentage` ($r = 0.564$).
- `Study_Hours_Per_Day` ($r = -0.013$) and `Attendance_Percentage` ($r = 0.001$) show negligible linear correlation with `Final_Percentage`.
- Zero outliers were detected across the four analyzed numeric features using the $1.5 \times \text{IQR}$ method.
