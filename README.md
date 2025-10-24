
# 🐧 Penguin Clustering (Unsupervised Learning)

## Overview
This project performs exploratory unsupervised learning on a penguin dataset to identify natural groupings based on biological measurements. The workflow includes data inspection, cleaning, preprocessing, clustering, dimensionality reduction, visualization, and basic cluster interpretation.

## Dataset Features
The dataset includes:
- Culmen length (mm)
- Culmen depth (mm)
- Flipper length (mm)
- Body mass (g)
- Sex

## Methods Used
- Data inspection (`info`, `describe`)
- Missing value handling
- Categorical encoding
- Feature scaling (`StandardScaler`)
- K-Means clustering
- PCA dimensionality reduction
- Cluster visualization

## Workflow Summary
1. Load dataset and inspect structure.
2. Remove rows missing key numeric measurements.
3. Impute missing categorical field (`sex`) using mode.
4. Encode categorical features using one-hot encoding.
5. Standardize numeric columns.
6. Choose a cluster count visually (Elbow-style loop).
7. Fit K-Means and generate cluster labels.
8. Visualize clusters in PCA-reduced space.
9. Analyze how clusters relate to biological measurements.

## Requirements
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
2. Open the notebook:
   ```bash
   jupyter notebook penguin_unsupervised_ml_clean.ipynb
   ```
3. Run cells sequentially to reproduce the clustering analysis and visualizations.

## Visualization Outputs
- PCA scatter plot showing cluster separation
- Feature-based scatter examining cluster characteristics

## Key Insights
Cluster groups can be interpreted based on variations in:
- Culmen measurements
- Body mass
- Flipper length

These patterns may reflect biological differences useful for research and classification tasks.

## Limitations
- Cluster count determined visually
- No additional clustering metrics included
- Missing data rows are dropped, reducing sample size

## Potential Improvements
- Evaluate silhouette or Davies–Bouldin scores
- Compare clustering methods (Agglomerative, DBSCAN)
- Save model artifacts for reuse

## 👤 Author

**Chinwendu Nancy Anabaraonye**
Data Scientist / Computational scientist
