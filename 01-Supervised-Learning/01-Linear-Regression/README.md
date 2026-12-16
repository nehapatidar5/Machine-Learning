# Insurance Charges Prediction using Linear Regression

### Project Overview

This project focuses on predicting medical insurance charges using Machine Learning. A Linear Regression model is trained to estimate insurance charges based on customer details such as age, BMI, smoking habits, children, medical consultations, hospital expenditure, and other related factors.

### Dataset Information

 Dataset link -> https://drive.google.com/file/d/1RfyamWIfKQULz981w3xOo78yIqAAlV3G/view

- Total Records: 1,338
- Total Features: 13
- Target Variable: "charges"
- Problem Type: Regression

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

### Project Workflow

1. Data Loading

Loaded the insurance dataset using Pandas.

2. Exploratory Data Analysis (EDA)

- Checked missing values.
- Checked duplicate records.
- Visualized numerical features using boxplots to identify outliers.

3. Data Preprocessing

- Handled missing numerical values using mean imputation.
- Checked duplicate records; no duplicates were found.
- Detected and handled outliers using the IQR method for selected columns.
- Applied Label Encoding to categorical features.

4. Model Building

- Separated independent features ("X") and the target variable ("y").
- Split the dataset into 80% training data and 20% testing data.
- Trained a Linear Regression model using Scikit-learn.

5. Model Evaluation

Evaluated model performance using the R² score.

**R² Score: 0.9544 (95.44%)**

### Conclusion

The Linear Regression model achieved an R² score of 95.44%, indicating that it explains a high proportion of the variation in insurance charges on the test dataset. The project demonstrates how data preprocessing and regression techniques can be used to predict medical insurance costs.