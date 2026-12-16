# Heart Disease Prediction Using Decision Tree Classifier

### Project Overview

This project uses a Decision Tree Classifier to predict whether a person has heart disease based on medical attributes such as age, sex, chest pain type, blood pressure, cholesterol, maximum heart rate, and other health-related features.

The goal is to classify patients into two categories:

- 0: No heart disease
- 1: Heart disease

### Dataset

Dataset link --> https://drive.google.com/file/d/16WlzhDQ8gJoBnAylr_qBlRM8yKkTX3ua/view

- Total Records: 303
- Total Features: 13 independent variables
- Target Variable: "target"
- Dataset Shape: 303 rows × 14 columns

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

### Data Preprocessing

- Checked dataset information and statistical summary.
- Checked missing values; no missing values were found.
- Identified and removed 1 duplicate record.
- Visualized the target distribution using a count plot.
- Used boxplots to identify potential outliers.
- Kept outliers because the dataset contains medical information.
- Used a correlation heatmap to understand relationships between features.

### Model Development

- Algorithm: Decision Tree Classifier
- Criterion: Gini
- Random State: 42
- Train-Test Split: 80:20
- Training Records: 241
- Testing Records: 61

### Model Evaluation

**Accuracy**

77.05%

### Confusion Matrix
```
[[25  4]
 [10 22]]
```

### Classification Report
```
      Class          | Precision | Recall | F1-Score
0 – No Heart Disease |   0.71    |  0.86  |  0.78
1 – Heart Disease    |   0.85    |  0.69  |  0.76
```

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

### Conclusion

The Decision Tree Classifier achieved an accuracy of 77.05% on the test dataset. The model performed better in identifying patients without heart disease than in identifying patients with heart disease. This project demonstrates how machine learning classification techniques can be applied to medical data. However, this model is for learning purposes and should not be used for actual medical diagnosis.