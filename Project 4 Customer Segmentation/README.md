# Customer Segmentation Using K-Means Clustering

## Project Overview

This project focuses on customer segmentation using K-Means clustering, an unsupervised machine learning algorithm.

The main objective is to identify different customer groups based on their demographic information, income, spending patterns and purchasing behaviour. These segments can help businesses understand their customers and develop more effective marketing strategies.

This project was completed as part of the Syntecxhub Machine Learning Internship.

## Project Objectives

- Understand customer purchasing behaviour.
- Clean and preprocess customer data.
- Perform exploratory data analysis (EDA).
- Apply feature engineering and feature scaling.
- Determine the optimal number of clusters using the Elbow Method.
- Perform customer segmentation using K-Means.
- Visualize customer clusters using PCA.
- Evaluate clustering quality using the Silhouette Score.
- Develop marketing recommendations for each customer segment.

## Dataset

**Dataset:** Customer Personality Analysis

**Dataset size:** 2,240 customer records and 29 original columns.

The dataset contains information about:

- Customer demographics
- Income and household information
- Product spending
- Purchasing channels
- Website activity
- Previous marketing campaign responses

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Methodology

### 1. Data Cleaning and Preprocessing
- Checked missing values and duplicate records.
- Replaced missing income values using median imputation.
- Investigated unusual income and birth-year values.
- Handled an extreme income value.
- Retained customer records for analysis.

### 2. Feature Engineering
Created additional features:
- Age
- Total_Spending
- Total_Children

### 3. Exploratory Data Analysis
- Customer age distribution
- Spending distribution
- Household composition
- Feature correlation analysis

### 4. Feature Selection and Transformation

Selected nine numerical features for clustering.

Applied log transformation to selected right-skewed features and used StandardScaler to standardize the numerical data.

### 5. Optimal Cluster Selection

Used the Elbow Method to examine different cluster numbers. K=3 was selected as the primary business segmentation model.

### 6. K-Means Clustering

Applied K-Means with three clusters to segment 2,240 customers.

### 7. PCA Visualization

Used Principal Component Analysis to reduce the nine-dimensional feature space into two dimensions for visualizing customer clusters.

### 8. Model Evaluation

Compared different cluster numbers using the Silhouette Score.

- K=2: 0.3355
- K=3: 0.2892
- K=4: 0.2282
- K=5: 0.1850
- K=6: 0.1832

Although K=2 achieved the highest Silhouette Score, K=3 was retained as the primary business model because it provided three more detailed customer segments.

## Customer Segmentation Results

| Cluster | Customers | Segment |
|---|---:|---|
| Cluster 0 | 896 | Low-Spending Customers |
| Cluster 1 | 659 | Medium-Spending Customers |
| Cluster 2 | 685 | High-Spending Customers |

### Cluster 0 – Low-Spending Customers
- Average income: 32,764.80
- Average spending: 72.27
- Marketing focus: Affordable promotions and personalized recommendations.

### Cluster 1 – Medium-Spending Customers
- Average income: 54,787.41
- Average spending: 674.79
- Marketing focus: Loyalty programmes and complementary product offers.

### Cluster 2 – High-Spending Customers
- Average income: 74,358.56
- Average spending: 1,237.30
- Marketing focus: Premium rewards, exclusive offers and customer retention.

## Marketing Campaign Analysis

The latest campaign response rates were:

| Cluster | Response Rate |
|---|---:|
| Cluster 0 | 8.48% |
| Cluster 1 | 14.26% |
| Cluster 2 | 23.94% |

Cluster 2 demonstrated the highest latest campaign response rate, while Cluster 0 had the lowest.

These findings can help businesses develop more targeted marketing strategies.

## Project Files

- `customer_segmentation_results.csv` – Customer records with assigned cluster labels.
- `customer_segmentation_kmeans.pkl` – Trained K-Means model.
- `customer_segmentation_scaler.pkl` – Feature scaling object.
- `customer_segmentation_pca.pkl` – PCA visualization model.
- `graphs/` – Project visualizations.

## Conclusion

This project demonstrates how K-Means clustering can be used to identify meaningful customer segments based on demographic and purchasing behaviour.

The analysis identified three customer groups with different income levels, spending patterns and campaign response behaviour.

These findings provide useful insights for developing targeted marketing strategies, improving customer engagement and supporting business decision-making.

## Internship

Completed as part of the Syntecxhub Machine Learning Internship.