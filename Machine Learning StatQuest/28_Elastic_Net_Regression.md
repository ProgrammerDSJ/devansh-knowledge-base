# Regularization Part 3: Elastic Net Regression

## Source Information
- **Title:** Regularization Part 3: Elastic Net Regression
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Elastic-Net, Regularization

---

## Overview

We know **Ridge** is great when all variables are useful, and **Lasso** is great for throwing away useless variables. But what if we don't know which situation we're in? Or what if we have 10,000 useless variables, but the useful ones are highly correlated? We combine them into **Elastic-Net Regression**!

---

## 1. The Best of Both Worlds

Elastic-Net Regression literally just adds BOTH penalties into the same equation.

`Minimize: Sum of Squared Residuals + (Ridge Penalty) + (Lasso Penalty)`
`Minimize: SSE + λ₁*(Slope²) + λ₂*(|Slope|)`

It uses Cross-Validation to determine BOTH `λ₁` and `λ₂`.

---

## 2. Why combining them fixes problems

What happens if you use pure Lasso on 100 correlated variables (e.g., 100 genes that do the exact same thing)?
- Lasso is trying to make things perfectly 0.
- It will randomly pick `1` of the genes to keep, and set the other `99` exactly to zero.
- This is fine for pure prediction, but terrible if you are a scientist trying to find out *which* biological pathways actually matter.

What happens if you use pure Ridge?
- Ridge will keep all 100 genes, and shrink the other 9,000 completely useless genes to tiny (but non-zero) decimals. 
- You still have 10,000 variables to look through.

### Elastic-Net to the Rescue
Due to having both penalties:
1. The **Lasso** part will happily push the 9,000 totally useless genes to Exactly 0.
2. The **Ridge** part will kick in for the 100 highly correlated useful genes, grouping them together and shrinking them uniformly to small but non-zero numbers!
3. Result: Your final model has 100 genes in it. The 9,000 useless ones are gone. The 100 correlated important ones are preserved for your biological research!

```mermaid
graph TD
    A[We have 10,000 Features. 100 Useful but Correlated, 9,900 Garbage]
    B{Which Regularization?} --> A
    B --> C[Lasso: Keeps 1 feature, deletes 9,999. Destroys biological insight.]
    B --> D[Ridge: Keeps all 10,000. Hard to read.]
    B --> E[Elastic-Net: Deletes 9,900 garbage. Keeps 100 correlated useful ones! Perfect!]
```

---

## Summary
- **Elastic-Net** adds both the L1 and L2 penalties!
- It leverages Cross-Validation to dial in the perfect ratio between Ridge-behavior and Lasso-behavior.
- It provides the Feature Selection of Lasso while preventing Lasso's annoying habit of deleting highly correlated useful variables!
