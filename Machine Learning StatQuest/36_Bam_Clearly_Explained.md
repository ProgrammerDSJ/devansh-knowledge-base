# Bam!!! Clearly Explained!!!

## Source Information
- **Title:** Bam!!! Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** LDA Math Details, StatQuest Lore

---

## Overview

This video is a deeper dive into the exact mathematical calculations behind Linear Discriminant Analysis (LDA), proving how the "Maximize Distance / Minimize Scatter" ratio is calculated using matrices. 

---

## 1. Review of the Goal

In LDA, we want to find a new axis (a projection) that satisfies the equation:
`Maximize: (Distance between means)² / (Variation within groups)`

Mathematically, this translates to maximizing ratio of the **Between-Class Scatter** to the **Within-Class Scatter**.

---

## 2. Calculating Within-Class Scatter (S_w)

If we have two groups (Normal and Mutant) plotted on a 2D graph (Gene 1 and Gene 2):

1. **Calculate the Covariance Matrix for the Normal group.** 
   - This tells us how Gene 1 and Gene 2 vary *internally* for Normal mice.
2. **Calculate the Covariance Matrix for the Mutant group.**
   - This tells us how Gene 1 and Gene 2 vary *internally* for Mutant mice.
3. **Add them together!**
   - `S_w = Cov(Normal) + Cov(Mutant)`
   - This matrix represents all the messy spread inside the categories that we want to minimize.

---

## 3. Calculating Between-Class Scatter (S_b)

1. Find the **Overall Dataset Mean** (the exact center dot of all mice combined).
2. Find the **Mean of the Normal Group**.
3. Find the **Mean of the Mutant Group**.
4. Calculate the distances from the individual Category Means to the Overall Dataset Mean. 
5. Multiply these distances to create the Between-Class Scatter Matrix (`S_b`).
   - This matrix represents the separation between the groups that we want to maximize.

---

## 4. Solving the Optimization (Eigenvectors!)

We want to maximize `S_b / S_w`.  
In linear algebra, division by a matrix is done by multiplying by its inverse (`S_w⁻¹`).

So we want to maximize:
`S_w⁻¹ × S_b`

Just like in PCA, the mathematical solution to finding the axis that maximizes this specific matrix multiplication is finding the **Eigenvectors and Eigenvalues**!

- The **Eigenvector** with the largest Eigenvalue is the physical line in space (LD1) that perfectly maximizes category separation!
- The second largest Eigenvector is LD2!

```mermaid
graph TD
    A[Calculate Within-Group Scatter: Sw] --> C[Combine Sw and Sb]
    B[Calculate Between-Group Scatter: Sb] --> C
    C --> D[Sw_inverse * Sb]
    D --> E[Compute Eigenvectors]
    E --> F[Largest Eigenvector is LD1! BAM!]
```

---

## Summary
- The intuition behind LDA is powered by solid linear algebra.
- **S_w** (Within-Class Scatter) tracks internal group messiness.
- **S_b** (Between-Class Scatter) tracks group separation.
- By computing the Eigenvectors of `(S_w⁻¹) × (S_b)`, we mathematically lock onto the perfect axis for Linear Discrimination. BAM!
