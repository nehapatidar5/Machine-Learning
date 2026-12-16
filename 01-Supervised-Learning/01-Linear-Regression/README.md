# Insurance Charges Prediction using Linear Regression

### Project Overview

This project uses Linear Regression to predict insurance charges based on customer details such as age, BMI, smoking status, number of children, medical expenses, and other features.

### Dataset

- Total records: 1,338
- Total columns: 13
- Target variable: "charges"
- "Dataset Link" (https://drive.google.com/file/d/1RfyamWIfKQULz981w3xOo78yIqAAlV3G/view)

### Data Preprocessing

- Checked and handled missing values using mean imputation for numerical columns.
- Checked duplicate records.
- Detected and handled outliers using the IQR method.
- Converted categorical columns into numerical values using Label Encoding.
- Final dataset after preprocessing: 1,030 rows and 13 columns.

### Model Building

- Algorithm: Linear Regression
- Independent variables: 12 features
- Dependent variable: "charges"
- Train-test split: 80:20
- Random state: 32

### Model Evaluation

- R² Score: 0.9544 (95.44%)

The model achieved an R² score of 95.44% on the test dataset, indicating that it explains a large proportion of the variation in insurance charges.

### Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Linear Regression

### Conclusion

The Linear Regression model successfully predicted insurance charges and achieved an R² score of 95.44% on the test dataset. This indicates a strong relationship between the selected input features and insurance charges.

The project helped understand data preprocessing, missing value handling, outlier detection, encoding, model training, and evaluation using a regression algorithm.
