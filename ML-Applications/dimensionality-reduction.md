# Dimensionality Reduction
# Overview
Dimensionality reduction is the process of representing data using fewer features or dimensions while trying to preserve information that is useful for analysis.

A dataset with many features can be difficult to visualize and computationally expensive to process. Some features may also be redundant or strongly correlated.
Why Reduce Dimensions?
- Reduce computational and storage requirements.
- Remove redundant representations.
- Make high-dimensional data easier to visualize.
- Help identify underlying structure.
- Potentially reduce noise and simplify later modelling.
Reducing dimensions can also remove useful information. The result should therefore be evaluated rather than assuming that fewer dimensions are always better.
Two Broad Approaches
1. Feature Selection
Feature selection keeps a subset of the original features.

Examples include:
- Filter methods, which score features using statistical measures.
- Wrapper methods, which evaluate feature subsets using a model.
- Embedded methods, which perform selection during model training.
The selected features retain their original meaning.
2. Feature Extraction
Feature extraction transforms the original features into a new, lower-dimensional representation.

Examples include:
- Principal Component Analysis (PCA)
- Singular Value Decomposition (SVD)
- Linear Discriminant Analysis (LDA)
The new dimensions may be combinations of the original features and can be harder to interpret individually.
Linear Algebra Foundations
Vectors and matrices
A dataset can be represented as a matrix:
\[
X \in \mathbb{R}^{m \times n}
\]
where \(m\) is the number of observations and \(n\) is the number of features.

Each row represents an observation, and each column represents a feature.
Linear independence and rank
The rank of a matrix is the number of linearly independent rows or columns.

If some features are exact linear combinations of other features, the data matrix has redundant dimensions and a rank smaller than the number of columns.
Singular Value Decomposition
A matrix \(X\) can be decomposed as:
\[
X = U\Sigma V^T
\]
where:
- \(U\) contains left singular vectors.
- \(\Sigma\) contains singular values.
- \(V^T\) is the transpose of the matrix of right singular vectors.
Large singular values represent directions that contribute more strongly to the matrix. Keeping only the largest singular values and their corresponding vectors gives a lower-rank approximation.

For a rank-\(k\) approximation:
\[
X_k = U_k \Sigma_k V_k^T
\]
This is a central idea behind SVD-based compression and dimensionality reduction.
Python Exploration: SVD
The following example creates a matrix and examines its singular values.
import numpy as np

X = np.array([
    [2, 4, 6, 8],
    [3, 6, 9, 12],
    [4, 8, 12, 16],
    [5, 10, 15, 20],
    [6, 12, 18, 24]
], dtype=float)

U, S, VT = np.linalg.svd(X, full_matrices=False)

print("Original shape:", X.shape)
print("U shape:", U.shape)
print("Singular values:", S)
print("VT shape:", VT.shape)
Construct a rank-k approximation
k = 1

X_approx = U[:, :k] @ np.diag(S[:k]) @ VT[:k, :]

print("Approximation:")
print(X_approx)

print("Approximation shape:", X_approx.shape)
The approximation has the same shape as the original matrix, but it is constructed using only the largest \(k\) singular values and their corresponding singular vectors. This reduces the number of components used to represent the matrix; it does not change the matrix's displayed dimensions.
Comparing the Approaches
Feature Selection	Feature Extraction
Selects existing features	Creates transformed features
Original feature meaning is retained	New dimensions may be less interpretable
Removes selected columns	Transforms the data
Example: filter-based selection	Examples: PCA and SVD


Applications
- Image compression
- Data visualization
- Recommendation systems
- Text and document analysis
- Pattern recognition
- Preprocessing for Machine Learning
Observations to Record
- Original matrix dimensions.
- Singular values and their relative sizes.
- Reconstruction error for different values of \(k\).
- How much detail is lost when fewer components are retained.
A useful reconstruction measure is the Frobenius norm:
error = np.linalg.norm(X - X_approx, ord="fro")
print("Reconstruction error:", error)
Key Takeaways
- Dimensionality reduction aims to represent data with fewer dimensions.
- Feature selection and feature extraction are different approaches.
- Matrix rank describes the number of linearly independent dimensions.
- SVD decomposes a matrix into singular vectors and singular values.
- A low-rank approximation retains selected components and discards the rest.
