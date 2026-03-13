# XGBoost in Python from Start to Finish

## Source Information
- **Title:** XGBoost in Python from Start to Finish
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Python, xgboost library, Cross Validation

---

## Overview

This video demonstrates exactly how to generate, format, and optimize an XGBoost Classifier using `pandas` and the `xgboost` Python library. It covers missing data, one-hot encoding, and hyperparameter tuning.

---

## 1. Preparing the Data

First, we load the dataset and handle the categorical variables. Because `xgboost` requires numeric inputs, we must aggressively one-hot encode text categories.

```python
import pandas as pd
import xgboost as xgb

# Missing data
# We DO NOT need to impute or drop it! XGBoost handles 'NaN' or '_' natively via Sparsity Awareness splits!
# Make sure to replace your text missing values (e.g. "?") with actual numpy NaN or 0 if appropriate.

# Explode categorical columns into multiple 1s and 0s
X_encoded = pd.get_dummies(X, columns=['city', 'phone_type', 'education'])
```

---

## 2. Building the Preliminary Model

Now we split the data into Training and Testing sets, and fit the standard model.
XGBoost comes with a built-in `scikit-learn`-compatible wrapper, so it behaves exactly like a standard Python tree.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X_encoded, y, random_state=42, stratify=y)

# Initialize the Classifier
clf_xgb = xgb.XGBClassifier(
    objective='binary:logistic',  # We are doing binary classification
    missing=None, 
    seed=42
)

# Fit it to the training data!
clf_xgb.fit(
    X_train, y_train,
    verbose=True,
    early_stopping_rounds=10, 
    eval_metric='aucpr', 
    eval_set=[(X_test, y_test)]
)
```

**What is `early_stopping_rounds=10`?**
If the algorithm builds 10 trees in a row, and the accuracy of the model on the Testing Dataset doesn't improve at all, XGBoost detects that you are overfitting and automatically terminates the training process early! This saves immense amounts of time.

---

## 3. Optimizing Parameters using GridSearchCV

XGBoost has dozens of hyperparameters. How do we tune the Learning Rate (`eta`), the Depth of the tree (`max_depth`), the Regularization (`lambda`), and the Pruning cutoff (`gamma`)?

We use a giant **Grid Search** with Cross Validation! We give it lists of numbers to try, and let the computer run the model overnight to find the absolute perfect combination.

```python
from sklearn.model_selection import GridSearchCV

# Define the grid of parameters to test
param_grid = {
    'max_depth': [3, 4, 5],
    'learning_rate': [0.1, 0.01, 0.05],
    'gamma': [0, 0.25, 1.0],
    'reg_lambda': [0, 1.0, 10.0],
    'scale_pos_weight': [1, 3, 5] # Used to handle heavily imbalanced datasets
}

# Run the giant Grid Search across 3-Folds of Cross Validation!
optimal_params = GridSearchCV(
    estimator=xgb.XGBClassifier(objective='binary:logistic', seed=42, subsample=0.9, colsample_bytree=0.5),
    param_grid=param_grid,
    scoring='roc_auc',
    verbose=0,
    n_jobs=10,  # Run 10 parallel CPUs!
    cv=3
)

optimal_params.fit(X_train, y_train)
print(optimal_params.best_params_)
```

---

## 4. Building the Final Champion Model!

Now that we extracted the absolute perfect grid of math parameters, we recreate the final object, dropping those numbers in. We also want to visualize our final decision path.

```python
# Build the perfect model
clf_xgb = xgb.XGBClassifier(
    seed=42,
    objective='binary:logistic',
    gamma=0.25,
    learn_rate=0.1,
    max_depth=4,
    reg_lambda=10.0,
    scale_pos_weight=3
)
clf_xgb.fit(X_train, y_train)

# Plot the confusion matrix securely!
from sklearn.metrics import plot_confusion_matrix

plot_confusion_matrix(clf_xgb, X_test, y_test, display_labels=["Stayed", "Churned"])

# Plot the first physical Tree in the massive forest!
import matplotlib.pyplot as plt

plt.figure(figsize=(10,10))
xgb.plot_tree(clf_xgb, num_trees=0) # 0 is the first tree
plt.show()
```

---

## Summary
- **Step 1:** Do not impute missing data. Let the engine handle it automatically.
- **Step 2:** Use `pd.get_dummies()` to explode all text categories into binary columns.
- **Step 3:** Use `early_stopping_rounds` to prevent the model from infinitely training until it painfully overfits.
- **Step 4:** Iterate through the complex math hyperparameters using `GridSearchCV` (`gamma`, `lambda`, `eta`).
- **Step 5:** Fit the final tree with the optimal `best_params_` block and visualize the performance!
