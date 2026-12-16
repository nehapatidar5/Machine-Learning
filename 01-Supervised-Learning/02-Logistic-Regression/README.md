# Bank Marketing Subscription Prediction Using Logistic Regression

### Project Overview

This project predicts whether a customer will subscribe to a term deposit (fixed deposit) based on their personal details, financial information, and previous marketing campaign interactions.

Since the target variable "y" contains two classes (Yes/No), this is a Binary Classification Problem. Logistic Regression is used to build the classification model.

### Dataset Information

Dataset link -> https://drive.google.com/file/d/1KEkAqdwojbLEjoafTvUt-LCcBqf8imQk/view

- Total Records: 41,199
- Total Features: 20
- Target Variable: "y"
- Total Columns: 21

The dataset contains customer information such as age, job, marital status, education, loan details, contact information, campaign history, and economic indicators.

### Data Preprocessing

The following preprocessing steps were performed:

1. Handling Missing Values: Missing numerical values were replaced with their column mean, while missing categorical values were replaced with their mode.
2. Handling Duplicates: Identified and removed 16 duplicate records.
3. Outlier Detection: Used boxplots to detect outliers.
4. Outlier Handling: Applied the IQR method to:
   - Duration
   - Campaign
   - Consumer Confidence Index ("cons.conf.idx")
5. Encoding: Applied Label Encoding to convert categorical columns into numerical values.

After preprocessing, the dataset contained 35,547 rows and 21 columns.

### Model Building

- Algorithm: Logistic Regression
- Independent Variables (X): 20 features
- Dependent Variable (y): Subscription status (Yes/No)
- Train-Test Split: 80% training and 20% testing
- Random State: 42

### Model Evaluation

The model was evaluated using Accuracy, Confusion Matrix, Precision, Recall, and F1-Score.

**Accuracy:** 93.25%

### Confusion Matrix
```
    Metric          |     Value
True Negative (TN)  |      6382
False Positive (FP) |      117
False Negative (FN) |      363
True Positive (TP)  |      248
```

### Classification Report
```
Class  | Precision | Recall | F1-Score
0 (No) |    0.95   | 0.98   | 0.96
1 (Yes)|    0.68   | 0.41   | 0.51
```

### Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Logistic Regression

### Conclusion

The Logistic Regression model achieved 93.25% accuracy. It performed well in predicting customers who did not subscribe to the term deposit. However, the recall for the positive class (Yes) was 41%, indicating that the model missed some customers who actually subscribed.