Solar Cell Library Analysis: PCA, t-SNE, & LDA

Project Overview
This project analyzes a combinatorial library of 549 solar cells categorized into four distinct groups based on their Back Contact (B.C.) materials. The goal was to visualize high-dimensional photovoltaic data, identify performance outliers, and compare various dimensionality reduction techniques to understand the dataset's underlying physical structure.

Dataset & Preprocessing
Features: Five measured photovoltaic properties: jsc, Voc, FF, Rsh, and Rs.

Normalization: Data was normalized using StandardScaler to prevent features with larger units from biasing the algorithms.


Dimensionality Reduction Workflow
1. Principal Component Analysis (PCA)

Initial Run: PCA was performed with five components, selecting the first three (PC1, PC2, PC3) for 3D visualization.

Variance: These three components initially explained 75.38% of the total variance.

Kaiser Criterion: Used to determine the number of significant components based on eigenvalues.


2. Outlier Detection & Refinement

Identification: Outliers were identified by calculating the Euclidean distance of each point from the origin in the 3D PCA space.

Analysis: The 5 cells with the greatest distance were flagged as outliers. Physical examination revealed they possessed extreme resistance values or performance defects.

Refinement: After removing these outliers, the first three PCs explained 88.65% of the variance, leading to a significantly more stable and clear representation.



🔬 Algorithm Comparison
The dataset was processed through three distinct lenses to capture different structural aspects:

Algorithm	Type	Core Objective	Impact on Data Visualization
PCA	Linear / Unsupervised	Maximize Variance	
Captures the broadest global structure of the library.

t-SNE	Non-linear / Unsupervised	Preserve Local Topology	
Highlights clusters by keeping similar cells close together.

LDA	Linear / Supervised	Maximize Class Separation	
Optimizes the visual distance between different Back Contact types.

Key Insights
Data Stability: Removing just 5 outliers improved the explained variance from ~75% to ~89%, proving the sensitivity of linear models to anomalous data points.

Feature Importance: While PCA is excellent for global trends, the combination of t-SNE and LDA provided a more nuanced view of how Back Contact materials physically influence cell performance.

Tech Stack
Language: Python (Pandas, NumPy)

Modeling: Scikit-Learn (PCA, t-SNE, LDA, StandardScaler)

Visualization: Matplotlib (3D Projection)
