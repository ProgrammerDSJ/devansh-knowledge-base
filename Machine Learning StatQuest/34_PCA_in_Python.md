# StatQuest: PCA in Python

## Source Information
- **Title:** StatQuest: PCA in Python
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Python Programming, scikit-learn, PCA implementation

---

## Overview

Implementing Principal Component Analysis in Python relies on standard libraries: `pandas` for data manipulation, `matplotlib` for plotting, and `scikit-learn` for the core ML math algorithms.

---

## 1. Preparing the Data

In Python, machine learning algorithms expect your data formatted as a standard DataFrame where the Rows are the Samples (e.g., individual Mice) and the Columns are the Features (e.g., Gene expressions).

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler

# Load data
df = pd.read_csv('my_data.csv')

# VERY IMPORTANT! (See Video 32)
# Center and Scale the data before running PCA
scaler = StandardScaler()
scaled_data = scaler.fit_transform(df)
```

---

## 2. Fitting the PCA Model

Using `scikit-learn`, computing the principal components takes exactly two lines of code!

```python
from sklearn.decomposition import PCA

# Instantiate the PCA object
pca = PCA()

# Fit the math and transform our scaled data onto the new components
pca_data = pca.fit_transform(scaled_data)
```

The output `pca_data` is an array where the columns are the new Principal Components (PC1, PC2).

---

## 3. Creating the Scree Plot

To figure out how many Principal Components actually matter, we inspect the **Explained Variance** inside the PCA object and plot it as a Scree Plot.

```python
import matplotlib.pyplot as plt
import numpy as np

# Calculate percentages for the plot
per_var = np.round(pca.explained_variance_ratio_ * 100, decimals=1)
labels = ['PC' + str(x) for x in range(1, len(per_var)+1)]

# Plot the Bar Chart
plt.bar(x=range(1, len(per_var)+1), height=per_var, tick_label=labels)
plt.ylabel('Percentage of Explained Variance')
plt.xlabel('Principal Component')
plt.title('Scree Plot')
plt.show()
```

If PC1 is huge and the rest are tiny, 2D reduction is perfectly valid!

---

## 4. Plotting the PCA Data (2D Visualization)

We grab the first two columns from `pca_data` and make a standard Scatter plot.

```python
import matplotlib.pyplot as plt

# Assigning columns for readability
pc1 = pca_data[:, 0]
pc2 = pca_data[:, 1]

# Make the scatter plot
plt.figure(figsize=(8,6))
plt.scatter(pc1, pc2, c='lightblue', edgecolor='black', s=100)

plt.xlabel(f"PC1 ({per_var[0]}%)")
plt.ylabel(f"PC2 ({per_var[1]}%)")
plt.title('My Awesome PCA Graph')
plt.grid(True, linestyle='--', alpha=0.5)
plt.show()
```

---

## 5. Reverse-Engineering the Important Genes

If your 2D PCA plot shows clear clusters (e.g., Healthy patients on the left, Sick patients on the right), you will want to know exactly which original variables caused them to separate!

We look at the **Loading Scores** (`pca.components_`).

```python
# Create a dictionary or series of the loading scores for PC1
loading_scores = pd.Series(pca.components_[0], index=df.columns)

# Sort them by their absolute value magnitude
sorted_loading_scores = loading_scores.abs().sort_values(ascending=False)

# Get the names of the Top 10 most influential variables on PC1
top_10_genes = sorted_loading_scores[0:10].index.values

print("Top 10 Genes responsible for separation:")
print(top_10_genes)
```

---

## Summary
- **Step 1:** Use `StandardScaler()` on your raw data.
- **Step 2:** Run `pca.fit_transform()`.
- **Step 3:** Analyze `pca.explained_variance_ratio_` to build a Scree Plot.
- **Step 4:** Plot `pca_data[:, 0]` against `pca_data[:, 1]` for a 2D cluster map.
- **Step 5:** Reverse engineer the clusters using `pca.components_[0]`.
