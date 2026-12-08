# Customer Clustering using K-Means and DBSCAN

## Overview

This project explores Unsupervised Machine Learning techniques using K-Means and DBSCAN clustering algorithms.

The objective is to identify patterns and group similar data points without using predefined labels during clustering.

The project uses the Wine dataset from Scikit-learn and applies dimensionality reduction techniques such as PCA and t-SNE to visualize the clustering results.

## Objectives

- Understand Unsupervised Machine Learning.
- Explore and preprocess the Wine dataset.
- Apply feature scaling using StandardScaler.
- Implement K-Means clustering.
- Implement DBSCAN clustering.
- Evaluate clustering performance using Silhouette Score.
- Visualize clusters using PCA.
- Explore high-dimensional data using t-SNE.
- Compare K-Means and DBSCAN results.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

**Wine Dataset**

The project uses the built-in Wine dataset available in Scikit-learn.

### Dataset Information

- Total Samples: 178
- Total Features: 13
- Target Classes: 3

### Features

The dataset contains chemical properties of wine, including:

- Alcohol
- Malic Acid
- Ash
- Alcalinity of Ash
- Magnesium
- Total Phenols
- Flavanoids
- Nonflavanoid Phenols
- Proanthocyanins
- Color Intensity
- Hue
- OD280/OD315 of Diluted Wines
- Proline

The original target labels are used for visualization, not for training the clustering algorithms.

## Project Workflow

### 1. Data Exploration

- Loaded the Wine dataset.
- Converted the dataset into a Pandas DataFrame.
- Checked dataset shape and information.
- Identified missing values.
- Generated descriptive statistics.
- Visualized alcohol distribution.
- Created a feature correlation heatmap.

### 2. Data Preprocessing

Applied StandardScaler to normalize the numerical features.

Feature scaling is important because clustering algorithms such as K-Means and DBSCAN are sensitive to differences in feature scales.

### 3. K-Means Clustering

Implemented K-Means to divide the dataset into three clusters.

Configuration:

- Number of Clusters: 3
- Random State: 42
- Initialization: 10 runs

The algorithm groups data points based on their distance from cluster centroids.

Cluster labels are added to the original dataset for further analysis.

### 4. K-Means Evaluation

Used Silhouette Score to evaluate the clustering quality.

The score measures how well each data point fits within its assigned cluster compared to other clusters.

### 5. DBSCAN Clustering

Implemented DBSCAN (Density-Based Spatial Clustering of Applications with Noise).

Configuration:

- Epsilon (eps): 2.5
- Minimum Samples: 5

DBSCAN identifies clusters based on data density and can also detect noise points that do not belong to any cluster.

Unlike K-Means, DBSCAN does not require the number of clusters to be specified beforehand.

### 6. DBSCAN Evaluation

Evaluated DBSCAN using:

- Number of clusters identified
- Number of noise points
- Silhouette Score when multiple clusters are available

Noise points are represented by the label `-1`.

### 7. Principal Component Analysis (PCA)

Applied PCA to reduce the original 13-dimensional dataset into two principal components.

Used PCA to:

- Visualize K-Means clusters.
- Visualize DBSCAN clusters.
- Understand data distribution.
- Compare clustering patterns.
- Examine explained variance.

### 8. t-SNE Visualization

Applied t-SNE (t-Distributed Stochastic Neighbor Embedding) to reduce the dataset into two dimensions.

Configuration:

- Components: 2
- Perplexity: 30
- Random State: 42
- Initialization: PCA

The resulting visualization helps explore local similarities and patterns within the dataset.

### 9. Model Comparison

Compared K-Means and DBSCAN using PCA visualizations.

The comparison focuses on:

- Number of clusters
- Noise detection
- Cluster distribution
- Silhouette Score
- Differences in clustering behavior

## Visualizations

The notebook includes:

- Alcohol distribution histogram
- Feature correlation heatmap
- K-Means clustering visualization
- DBSCAN clustering visualization
- PCA visualization
- t-SNE visualization
- K-Means vs DBSCAN comparison

## Installation and Setup

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd <repository-folder>
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

`Customer_Clustering_using_K_Means_and_DBSCAN_with_PCA_and_t_SNE.ipynb`

Run the cells sequentially to perform data exploration, clustering, evaluation and visualization.

## Key Learnings

- Understanding Unsupervised Machine Learning.
- Learning the difference between K-Means and DBSCAN.
- Understanding the importance of feature scaling.
- Evaluating clustering performance using Silhouette Score.
- Understanding density-based clustering and noise detection.
- Reducing dimensionality using PCA.
- Visualizing high-dimensional data using t-SNE.
- Comparing different clustering algorithms.

## Conclusion

This project demonstrates how Unsupervised Machine Learning can identify patterns and group similar observations without predefined labels.

By implementing K-Means and DBSCAN, the project explores two different clustering approaches and their behavior on the Wine dataset.

PCA and t-SNE provide useful visualizations for understanding the structure of high-dimensional data.

---

**Author:** Ayush Pal

**Tools:** Python | Pandas | NumPy | Scikit-learn | Matplotlib | Seaborn
