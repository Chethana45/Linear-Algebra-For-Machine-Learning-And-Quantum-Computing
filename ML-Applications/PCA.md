# Principal Component Analysis (PCA)
# Overview
Principal Component Analysis (PCA) is a dimensionality-reduction technique. It transforms a dataset into a new coordinate system whose axes are ordered by the amount of variation they capture.

The new axes are called principal components. The first principal component captures the greatest possible variance, and each following component captures the greatest remaining variance while being orthogonal to the previous components.
# Why PCA?
Datasets may contain many features, some of which are correlated or redundant. PCA can help to:
- Represent data using fewer dimensions.
- Reduce redundancy caused by correlated features.
- Visualize datasets with many features.
- Make some downstream computations more manageable.
PCA does not automatically select the most meaningful features for every task. It preserves directions of high variance, which may not always correspond to the most useful information for a prediction problem.
Linear Algebra Concepts
1. Mean-centering
For each feature, subtract its mean from every observation. This moves the data so that each feature has mean zero.

For a data matrix \(X\), the centered matrix is:
\[
X_c = X - \mu
\]
where \(\mu\) is the vector of feature means, broadcast across the observations.
2. Covariance matrix
The sample covariance matrix of centered data is:
\[
C = \frac{1}{n-1}X_c^T X_c
\]
where \(n\) is the number of observations.

The diagonal entries describe the variance of individual features. The off-diagonal entries describe how pairs of features vary together.
3. Eigenvalues and eigenvectors
For a square matrix \(C\), an eigenvector \(v\) and its eigenvalue \(\lambda\) satisfy:
\[
Cv = \lambda v
\]
For PCA applied to the covariance matrix:
- Eigenvectors give the principal directions.
- Eigenvalues indicate the variance along those directions.
- Larger eigenvalues correspond to directions that capture more variance.
4. Explained variance ratio
The proportion of total variance explained by component \(i\) is:
\[
\text{Explained Variance Ratio}_i =
\frac{\lambda_i}{\sum_j \lambda_j}
\]
The cumulative explained variance helps decide how many components to retain.
Typical PCA Workflow
1. Arrange the dataset as rows = observations and columns = features.
2. Handle missing values and check feature scales.
3. Standardize features when their scales or units differ substantially.
4. Center the data.
5. Compute principal components using an eigendecomposition or SVD.
6. Sort components by decreasing explained variance.
7. Select the required number of components.
8. Project the original data onto the selected components.
9. Inspect explained variance and visualize the result.
Python Exploration
The following example uses a small illustrative dataset. It standardizes the features before applying PCA because height, weight, and age use different scales.
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

data = pd.DataFrame({
    "Height": [150, 160, 170, 180, 190],
    "Weight": [50, 55, 65, 75, 85],
    "Age": [20, 22, 25, 28, 30]
})

# Standardize the features
scaler = StandardScaler()
X_scaled = scaler.fit_transform(data)

# Reduce three features to two principal components
pca = PCA(n_components=2)
X_reduced = pca.fit_transform(X_scaled)

print("Reduced data:")
print(X_reduced)

print("Explained variance ratio:")
print(pca.explained_variance_ratio_)

print("Total variance retained:")
print(pca.explained_variance_ratio_.sum())
Visualize the reduced data
plt.scatter(X_reduced[:, 0], X_reduced[:, 1])
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.title("PCA: Data in Two Principal Components")
plt.grid(True)
plt.show()
Observations to Record
After running the experiment, record:
- The shape of the original dataset.
- The shape after PCA.
- The explained variance ratio of each component.
- The cumulative variance retained by the selected components.
- What information may have been lost by reducing the dimensions.
Key Takeaways
- PCA is based on variance, covariance, eigenvectors, and eigenvalues.
- Principal components are orthogonal directions.
- Components are ordered by the variance they explain.
- Standardization is important when features have substantially different scales.
- PCA is an unsupervised transformation; it does not use target labels.
Further Exploration
- Compare PCA results with and without standardization.
- Try retaining one, two, and three components.
- Apply PCA to a larger dataset.
- Compare a covariance-matrix eigendecomposition with an SVD-based implementation.
