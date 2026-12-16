# Bank Term Deposit Subscription Prediction using Logistic Regression

### Project Overview

This project aims to predict whether a bank customer will subscribe to a term deposit based on their demographic details, financial information, and previous marketing campaign interactions.

Since the target variable contains two classes (Yes/No), this is a Binary Classification problem. Logistic Regression is used to build the predictive model.

### Dataset Information

Dataset link -> https://drive.google.com/file/d/1KEkAqdwojbLEjoafTvUt-LCcBqf8imQk/view

- Total Records: 41,199
- Total Features: 20 independent features and 1 target variable
- Target Variable: "y"
- Problem Type: Binary Classification

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

### Project Workflow

1. Data Loading

Loaded the bank marketing dataset using Pandas with a semicolon (";") separator.

2. Exploratory Data Analysis (EDA)

- Checked dataset structure and data types.
- Identified missing values.
- Checked duplicate records.
- Visualized numerical features using boxplots to identify outliers.

3. Data Preprocessing

- Handled missing numerical values using mean imputation.
- Handled missing categorical values using mode imputation.
- Removed 16 duplicate records.
- Detected and removed outliers from selected numerical columns using the IQR method.
- Applied Label Encoding to categorical features.

4. Model Building

- Separated independent features ("X") and the target variable ("y").
- Split the dataset into 80% training data and 20% testing data.
- Trained a Logistic Regression model using Scikit-learn.

5. Model Evaluation

The model was evaluated using Accuracy, Confusion Matrix, Precision, Recall, and F1-score.

**Accuracy: 93.25%**

### Confusion Matrix:

- True Negative (TN): 6382
- False Positive (FP): 117
- False Negative (FN): 363
- True Positive (TP): 248

### Classification Report:
```
Metric    | Class 0 (No) | Class 1 (Yes)
Precision |    0.95      |    0.68
Recall    |    0.98      |    0.41
F1-score  |    0.96      |    0.51
```

### Conclusion

The Logistic Regression model achieved an accuracy of 93.25%. It performed well in predicting customers who would not subscribe to a term deposit. However, the recall for the Yes class was 0.41, indicating that the model missed some potential subscribers.

This project demonstrates the use of Logistic Regression for binary classification and the importance of evaluating performance using multiple classification metrics, especially when dealing with imbalanced datasets.