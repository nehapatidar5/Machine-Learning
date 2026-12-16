# K-Means Clustering on Cricket Player Statistics

### Project Overview

This project uses the K-Means Clustering algorithm to group cricket players based on their batting performance and experience. It analyzes batting statistics such as matches played, runs scored, batting average, strike rate, hundreds, fifties, and experience to identify different player profiles.

### Dataset

Dataset --> https://drive.google.com/file/d/16Adtjs1CnVKnwoJP3ZEuCOpGzV-Qs220/view?usp=sharing

The dataset contains cricket player statistics, including:

- Matches (Mat)
- Innings (Inns)
- Not Outs (NO)
- Runs
- Highest Score (HS)
- Batting Average (Ave)
- Balls Faced (BF)
- Strike Rate (SR)
- Hundreds (100)
- Fifties (50)
- Ducks (0)
- Experience (Exp)

### Data Preprocessing

- Explored the dataset using "head()", "shape", "info()", and "describe()".
- Checked missing values and duplicate records.
- Performed Exploratory Data Analysis using histograms, boxplots, and a correlation heatmap.
- Selected numerical features for clustering.
- Applied StandardScaler to standardize the selected features.

### Model Development

- Algorithm: K-Means Clustering
- Number of Clusters: 4
- Random State: 42
- Used the Elbow Method to analyze WCSS and select the number of clusters.
- Assigned cluster labels to the dataset.

### Cluster Analysis

Analyzed the average batting statistics of all four clusters.

- Cluster 0: Comparatively lower match and run totals.
- Cluster 1: Higher match and run totals than Cluster 0.
- Cluster 2: Highest match, innings, runs, and experience-related totals.
- Cluster 3: Highest batting average and strike rate.

### PCA Visualization

Applied Principal Component Analysis (PCA) to reduce the scaled features to two dimensions (PC1 and PC2) and visualize the four clusters using a scatter plot.

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / VS Code

### Conclusion

The K-Means Clustering algorithm grouped cricket player records into four clusters based on their batting statistics and experience. The cluster analysis identified different player profiles based on overall performance, runs, batting average, and strike rate. PCA visualization helped represent these clusters in a two-dimensional space.