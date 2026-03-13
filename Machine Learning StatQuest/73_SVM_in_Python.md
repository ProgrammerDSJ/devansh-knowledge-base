# Support Vector Machines in Python from Start to Finish

## Source Information
- **Title:** Support Vector Machines in Python from Start to Finish
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Python, scikit-learn, SVM, PCA Plotting

---

## Overview

Implementing Support Vector Machines in python requires careful scaling and hyperparameter tuning (`C` and `gamma`) via `GridSearchCV`.

---

## 1. Preparing the Data (Scaling)

Because SVMs rely heavily on calculating literal physical geometric distances (especially Radial Basis Function kernels), your variables **MUST BE SCALED**. If "Weight" is measured in `0.01` grams, and "Age" is measured in `500` weeks, the Age axis will geometrically overwhelm the Weight axis. The SVM will draw a straight vertical line completely ignoring Weight.

```python
import pandas as pd
from sklearn.svm import SVC
from sklearn.preprocessing import scale
from sklearn.model_selection import train_test_split

# Deal with Missing Data
df_no_missing = df.loc[(df['ca'] != '?') & (df['thal'] != '?')]

# One-hot encode categorical data
X_encoded = pd.get_dummies(X, columns=['cp', 'restecg', 'slope', 'thal'])

# SPLIT FIRST
X_train, X_test, y_train, y_test = train_test_split(X_encoded, y, random_state=42)

# SCALE SECOND!
# Always scale the training data, then apply that exact mean/std deviation to scale the testing data!
X_train_scaled = scale(X_train)
X_test_scaled = scale(X_test)
```

---

## 2. Fitting the Preliminary Model

```python
# Initialize the SVM using the default Radial Basis Function Kernel
clf_svm = SVC(random_state=42)
clf_svm.fit(X_train_scaled, y_train)

# Plot Confusion Matrix
from sklearn.metrics import plot_confusion_matrix
plot_confusion_matrix(clf_svm, X_test_scaled, y_test, display_labels=["No HD", "Yes HD"])
```

---

## 3. Optimizing via Cross-Validation (C and Gamma)

We need to tune two massive Hyperparameters.
- **`C` (Regularization):** Controls the "Soft Margin." 
  - `Small C:` Allows massive amounts of mistakes. Generates a gigantic margin that heavily ignores outliers. (Underfitting).
  - `Large C:` Is a harsh authoritarian dictator. Forces the margin to be incredibly strict. Desperately attempts to classify every single training dot perfectly. (Overfitting).
- **`gamma`:** Controls the size of the RBF Gravity Well (similarity radius).

```python
from sklearn.model_selection import GridSearchCV

# Try C from 0.5 to 100, try gammas from 0.001 to 1.0!
param_grid = [
    {
        'C': [0.5, 1, 10, 100],
        'gamma': ['scale', 1, 0.1, 0.01, 0.001, 0.0001],
        'kernel': ['rbf']
    }
]

optimal_params = GridSearchCV(
    SVC(),
    param_grid,
    cv=5,
    scoring='accuracy'
)

optimal_params.fit(X_train_scaled, y_train)
print(optimal_params.best_params_)
# Output e.g., {'C': 10, 'gamma': 0.001, 'kernel': 'rbf'}
```

---

## 4. Visualizing complex SVM boundaries using PCA

How do we physically visualize an RBF classification boundary if the original data had 14 dimensions (14 variables)? 
We smash it down to 2 Dimensions using **Principal Component Analysis (PCA)**!

```python
# Create the perfectly optimized SVM
clf_svm = SVC(random_state=42, C=10, gamma=0.001)
clf_svm.fit(X_train_scaled, y_train)

# Run PCA on the 14-dimensional training data to shrink it!
from sklearn.decomposition import PCA
import numpy as np
import matplotlib.pyplot as plt

pca = PCA()
X_train_pca = pca.fit_transform(X_train_scaled)

# The X-axis is PC1. The Y-axis is PC2.
# Now that it's 2D, we can physically draw a beautiful scatterplot with the SVM Boundary Line mapped directly over it!
```

---

## Summary
- **Data Scaling** is an absolute mandatory requirement because SVM relies on uniform geometric distance measurements.
- **Parameter `C`** controls the Soft Margin (High C = zero mistakes allowed).
- **Parameter `gamma`** controls the RBF Similarity Radius.
- **PCA** is utilized post-computation to crush the 14D training dataset into 2D simply so we can physically graph the boundary line for human eyes!
