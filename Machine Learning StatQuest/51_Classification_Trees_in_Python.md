# Classification Trees in Python from Start to Finish

## Source Information
- **Title:** Classification Trees in Python from Start to Finish
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Python, scikit-learn, Decision Trees, Cost Complexity Pruning

---

## Overview

This video demonstrates exactly how to generate, prune, and visualize a Decision Tree using `pandas` and `scikit-learn` in Python. 

---

## 1. Preparing the Data (Handling Missing Values)

`scikit-learn`'s Decision Trees **DO NOT natively support missing data** (unlike R's `rpart`). If you have missing data, you must deal with it manually before training.

```python
import pandas as pd

# Load the dataset
df = pd.read_csv('processed_cleveland.data', header=None)

# Option A: Missing data is a tiny fraction of the dataset (e.g., 6 rows out of 300)
# Simply drop those rows!
df_no_missing = df.loc[(df[11] != '?') & (df[12] != '?')]

# Option B: Missing data is prevalent
# Impute the missing numbers or use advanced algorithms that support missing values (like XGBoost).
```

---

## 2. One-Hot Encoding the Categorical Data

`scikit-learn`'s Decision Trees **only support continuous numeric input**. If your column represents a Category (e.g., "Chest Pain Type" where 1=Typical, 2=Atypical, 3=Non-anginal, 4=Asymptomatic), Python will mathematically assume that Type 4 is "larger" than Type 1.

We must **One-Hot Encode** it using `pd.get_dummies()`.

```python
# Convert categorical features into multiple columns of 0s and 1s
X_encoded = pd.get_dummies(X, columns=['chest_pain', 'rest_ecg', 'slope', 'thal'])
```

---

## 3. Building the Preliminary Tree

Now we split the data into Training and Testing sets, and fit the standard model.

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X_encoded, y, random_state=42)

# Create and Fit
clf_dt = DecisionTreeClassifier(random_state=42)
clf_dt = clf_dt.fit(X_train, y_train)
```

At this stage, the Tree is massive and **100% overfitted** to the training data.

---

## 4. Cost Complexity Pruning (Choosing Alpha)

To stop the overfitting, we use **Weakest Link Pruning** to find the optimal Alpha (`ccp_alpha`).
We extract all the possible alphas from the unpruned tree, test them, and pick the best one.

```python
# Extract all the possible alpha values calculated by scikit-learn
path = clf_dt.cost_complexity_pruning_path(X_train, y_train)
ccp_alphas = path.ccp_alphas
ccp_alphas = ccp_alphas[:-1] # Remove the absolute maximum alpha (which creates a 1-node tree)

# Create an array to hold all the testing trees
alpha_loop_values = []

# Fit a different tree for every single alpha using 5-Fold Cross Validation!
from sklearn.model_selection import cross_val_score
import numpy as np

for ccp_alpha in ccp_alphas:
    clf_dt = DecisionTreeClassifier(random_state=0, ccp_alpha=ccp_alpha)
    scores = cross_val_score(clf_dt, X_train, y_train, cv=5)
    alpha_loop_values.append([ccp_alpha, np.mean(scores), np.std(scores)])
```

We look at a plot of `alpha_loop_values` and pick the exact Alpha that produced the highest Cross-Validation accuracy score. (e.g., `0.016`)

---

## 5. Building the Final Champion Tree!

We recreate the object, dropping in the exact `ccp_alpha` we just found.

```python
# Build the perfect tree
clf_dt_pruned = DecisionTreeClassifier(random_state=42, ccp_alpha=0.016)
clf_dt_pruned = clf_dt_pruned.fit(X_train, y_train)

# Plot it!
from sklearn.tree import plot_tree
import matplotlib.pyplot as plt

plt.figure(figsize=(15, 7.5))
plot_tree(clf_dt_pruned, 
          filled=True, 
          rounded=True, 
          class_names=["No Heart Disease", "Yes Heart Disease"], 
          feature_names=X_encoded.columns)
plt.show()
```

---

## Summary
- **Step 1:** Fix missing data. (Scikit-learn Trees crash on `NaN`).
- **Step 2:** One-Hot Encode categories using `pd.get_dummies()`.
- **Step 3:** Use `cost_complexity_pruning_path` to extract the `ccp_alpha` possibilities.
- **Step 4:** Iterate through the alphas using 5-Fold Cross Validation to find the optimal pruning point.
- **Step 5:** Fit the final tree and use `plot_tree()` to visualize your masterpiece!
