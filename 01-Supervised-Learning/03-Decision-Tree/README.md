# Heart Disease Prediction using Decision Tree Classifier

### Project Overview

This project uses a Machine Learning classification algorithm to predict whether a person has heart disease based on medical attributes. A Decision Tree Classifier is trained on the dataset to classify patients into two categories: presence or absence of heart disease.

### Dataset Information

Dataset link -> https://drive.google.com/file/d/16WlzhDQ8gJoBnAylr_qBlRM8yKkTX3ua/view

- Dataset: "heart-1.csv"
- Total Records: 303 (before removing duplicates)
- Total Features: 13
- Target Variable: "target"
  - "0" – No heart disease
  - "1" – Heart disease

### Features

The dataset includes:

- Age and sex
- Chest pain type ("cp")
- Resting blood pressure ("trestbps")
- Cholesterol ("chol")
- Fasting blood sugar ("fbs")
- Resting ECG ("restecg")
- Maximum heart rate ("thalach")
- Exercise-induced angina ("exang")
- ST depression ("oldpeak")
- Slope, number of major vessels ("ca"), and thalassemia ("thal")

### Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

### Project Workflow

1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Examined dataset information and statistical summaries.
- Checked data types and target distribution.

2. Data Cleaning

- Checked for missing values; no missing values were found.
- Identified and removed 1 duplicate record.
- Checked for outliers using boxplots.
- Outliers were retained because the dataset contains medical data.

3. Exploratory Data Analysis (EDA)

- Visualized the target variable using a count plot.
- Analyzed feature correlations using a heatmap.
- Used boxplots to examine the distribution of numerical features.

4. Model Building

- Separated the independent features ("X") and dependent variable ("y").
- Split the data into training and testing sets using an 80:20 ratio.
- Used "random_state=42" for reproducibility.
- Trained a Decision Tree Classifier using the Gini criterion.

5. Model Evaluation

Evaluated the model using:

- Accuracy Score
- Confusion Matrix
- Classification Report

### Model Performance

Algorithm: Decision Tree Classifier
```
Metric             | Score
Accuracy           | 77.05%
Precision (Class 0)| 0.71
Recall (Class 0)   | 0.86
F1-score (Class 0) | 0.78
Precision (Class 1)| 0.85
Recall (Class 1)   | 0.69
F1-score (Class 1) | 0.76
```

### Confusion Matrix
```
[[25  4]
 [10 22]]
```

### Conclusion

The Decision Tree Classifier achieved an accuracy of 77.05% on the test dataset. The model performed better in identifying patients without heart disease than in identifying patients with heart disease. This project demonstrates how machine learning classification techniques can be applied to medical data.

Note: This project is developed for learning purposes and should not be used for actual medical diagnosis.