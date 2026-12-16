# Customer Churn Prediction Using Random Forest Classifier

### Project Overview

This project uses a Random Forest Classifier to predict whether a customer is likely to leave a telecom service provider. It analyzes customer demographics, service subscriptions, contract details, tenure, and billing information to identify potential churn.

The target variable is "Churn":

- No: Customer stays with the company.
- Yes: Customer leaves the company.

### Dataset

Dataset link --> https://drive.google.com/file/d/1isrr7u_yfh69vSUAMD9oMY2P_x2YnhTu/view?pli=1

- Original Records: 7,043
- Total Features: 20 independent variables
- Target Variable: "Churn"
- Original Dataset Shape: 7,043 rows × 21 columns

### Data Preprocessing

- Explored the dataset using "head()", "tail()", "info()", and "describe()".
- Checked missing values.
- Converted "TotalCharges" from object to numeric using "pd.to_numeric()" with "errors='coerce'".
- Removed rows containing missing values after conversion.
- Final dataset contained 7,032 records.
- Dropped the unnecessary "customerID" column.
- Applied Label Encoding to categorical independent variables.
- Separated the independent features ("X") and target variable ("y").
- Used stratified train-test splitting to maintain the target class distribution.

### Model Development

- Algorithm: Random Forest Classifier
- Number of Estimators: 100
- Train-Test Split: 80:20
- Random State: 0
- Training Records: 5,625
- Testing Records: 1,407

### Model Evaluation

**Accuracy**

79.82%

### Confusion Matrix
```
[[939 200]
 [ 94 174]]
```

### Interpretation

- True Negatives: 939
- False Positives: 200
- False Negatives: 94
- True Positives: 174

The model correctly predicted 939 customers who did not churn and 174 customers who churned.

### Hyperparameter Experimentation

Tested different values of "n_estimators":

"[50, 60, 100, 200, 300, 400, 500, 600, 700, 800, 900, 1000]"

The accuracy varied across different numbers of trees. The notebook reports an accuracy of approximately 80.03% for 100 estimators in this experiment.

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

### Conclusion

The Random Forest Classifier achieved an accuracy of approximately 79.82% with 100 estimators. The model was also evaluated using a confusion matrix and different numbers of estimators. This project demonstrates how machine learning can help identify customers who may leave a telecom service provider and support customer retention strategies.