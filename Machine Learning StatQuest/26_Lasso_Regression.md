# Regularization Part 2: Lasso (L1) Regression

## Source Information
- **Title:** Regularization Part 2: Lasso (L1) Regression
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Regularization, Lasso Regression, Feature Selection

---

## Overview

We know that **Ridge Regression (L2)** adds a penalty equal to `λ * (Slope²)` to prevent overfitting. **Lasso Regression (L1)** does the exact same thing, but it penalizes the *Absolute Value* of the slope instead of the square! This tiny mathematical change leads to a massive, fundamental difference in how the algorithm behaves.

---

## 1. The Lasso Penalty equation

Standard equation to minimize:
`Minimize: Sum of Squared Residuals`

Lasso equation to minimize:
`Minimize: Sum of Squared Residuals + λ * |Slope|`

*(Note the absolute value lines `| |` instead of the square `²`)*

---

## 2. The Big Difference: Variable Selection!

Let's imagine we are predicting Size using Two variables: Weight and Astrological Sign.

### What Ridge (L2) Does:
- It shrinks the useless Astrological Sign slope close to zero.
- e.g., Slope = `0.000000001`
- It's functionally useless, but the computer still *keeps* the variable in the model indefinitely. If you have 10,000 variables (like gene expressions), Ridge keeps all 10,000 in the final model, just with tiny slopes.

### What Lasso (L1) Does:
- Because the penalty is Absolute Value rather than Squared, the math geometry actually pushes useless variables all the way to **Exactly Zero**!
- Slope = `0.0000`
- The astological sign is completely removed from the math equation.

```mermaid
graph LR
    A[We have 10,000 genes to track] --> B{Which method do we use?}
    B -->|Ridge| C[Keeps all 10,000 genes, shrinks slopes]
    B -->|Lasso| D[Sets 9,990 genes to Exactly 0. Keeps only the 10 important ones!]
```

---

## 3. Why is this useful?

Lasso is inherently performing **Feature Selection**. 

When you have datasets with millions of columns but only a few dozen are actually important, Lasso will throw away all the useless columns for you. This makes the resulting model incredibly simple to read, fast to compute, and easy to explain to stakeholders.

---

## Summary
- **Lasso Regression (L1)** adds a penalty of `λ * |Slope|`.
- It shrinks the parameters, just like Ridge.
- **The key difference:** Lasso can shrink useless slopes to **Exactly 0**, effectively deleting them from the model.
- Because of this, Lasso is amazing for **Feature Selection** when you have thousands of useless variables!
