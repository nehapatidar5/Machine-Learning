# Customer Churn Prediction using Random Forest Classifier

### Project Overview

This project uses Machine Learning to predict whether a customer is likely to leave a telecommunications service. A Random Forest Classifier is trained using customer information, account details, subscribed services, and billing information to classify customers as either Churn or No Churn.

### Dataset Information

Dataset --> https://drive.google.com/file/d/1isrr7u_yfh69vSUAMD9oMY2P_x2YnhTu/view?pli=1

- Dataset: "customer_churn.csv"
- Original Records: 7,043
- Records after handling missing values: 7,032
- Original Features: 20 independent variables and 1 target variable.
- Target Variable: "Churn"
  - "Yes" – Customer has left the service.
  - "No" – Customer has continued the service.

### Features

The dataset includes:

- Customer demographics: gender, SeniorCitizen, Partner, Dependents
- Account information: tenure, Contract, PaymentMethod, PaperlessBilling
- Services: PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies
- Billing information: MonthlyCharges, TotalCharges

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
- Examined the first and last records.
- Checked dataset shape, data types, and statistical summaries.
- Explored the dataset to understand its structure.

2. Data Cleaning

- Checked for missing values.
- Converted "TotalCharges" from object to numeric using "pd.to_numeric()" with "errors='coerce'".
- Converted invalid values into NaN and removed those records.
- Dropped the "customerID" column because it is an identifier and not required for prediction.

3. Exploratory Data Analysis (EDA)

- Examined the dataset using descriptive statistics.
- Checked missing values and data types.
- Explored customer and service-related features.

4. Data Preprocessing

- Applied Label Encoding to categorical independent variables.
- Separated the independent variables ("X") and dependent variable ("y").
- Split the data into training and testing sets using an 80:20 ratio.
- Used "stratify=y" to maintain the target class distribution in both sets.
- Used "random_state=0" for reproducibility.

5. Model Building

- Implemented a Random Forest Classifier.
- Used "n_estimators=100", meaning the model uses 100 decision trees.
- Trained the model on the training dataset.

6. Model Evaluation

Evaluated the model using:

- Accuracy Score
- Confusion Matrix

### Model Performance

Algorithm: Random Forest Classifier

Number of Trees: 100

Accuracy: 79.82%

### Confusion Matrix
```
[[939 200]
 [ 94 174]]
```

```
Metric               |  Value
True Negatives (TN)  |   939
False Positives (FP) |   200
False Negatives (FN) |   94
True Positives (TP)  |   174
```

### Conclusion

The Random Forest Classifier achieved an accuracy of 79.82% on the test dataset. The model correctly predicted a substantial number of customers who stayed with the service as well as customers who churned. This project demonstrates how machine learning can be used to analyze customer information and predict customer churn, helping businesses identify customers who may leave their services.