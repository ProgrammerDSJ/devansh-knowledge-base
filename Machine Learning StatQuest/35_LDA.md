# StatQuest: Linear Discriminant Analysis (LDA) clearly explained.

## Source Information
- **Title:** StatQuest: Linear Discriminant Analysis (LDA) clearly explained.
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** LDA, Dimensionality Reduction, Classification

---

## Overview

While **PCA** tries to find the axes that maximize the *overall Variance* in a dataset, **Linear Discriminant Analysis (LDA)** tries to find axes that *maximize the separation between known categories*.

---

## 1. The Core Difference between PCA and LDA

Both PCA and LDA take high-dimensional data and squash it down into 2D or 1D lines so humans can see it. But their internal goals are fundamentally different!

### Principal Component Analysis (Unsupervised!)
- PCA **ignores labels**.
- It does not know which mice are Normal and which are Mutant.
- It only looks at the raw numbers (Gene expressions) and finds the axis where EVERYTHING is the most spread out (Maximum Variance).
- **Result:** Sometimes, the Normal mice and Mutant mice cluster perfectly. Sometimes, they end up completely jumbled together.

### Linear Discriminant Analysis (Supervised!)
- LDA **requires labels**.
- It knows exactly which mice are Normal and which are Mutant.
- Instead of just spreading everything out, LDA intentionally calculates the one axis that pushes the Normal mice group as far away from the Mutant mice group as mathematically possible!
- **Result:** Identifies the exact combination of variables that best defines the differences between categories!

```mermaid
graph TD
    A[Reduce Dimensions] --> B{Do you have Labels?}
    B -->|No Labels| C[PCA: Unsupervised]
    B -->|Yes Labels| D[LDA: Supervised]
    C --> E[Maximizes Overall Spread]
    D --> F[Maximizes Cluster Separation]
```

---

## 2. The Math behind LDA (Intuition)

If we want to smash 2D data down into a 1D line to separate Normal vs Mutant...

**Goal 1: Maximize Distance Between Means**
- We want the average of the Normal group to be as far away from the average of the Mutant group as possible on the new line.

**Goal 2: Minimize Variation Within Categories**
- But we also want all the Normal mice to clump tightly together around their own mean. (If they spread too far out, they will overlap the Mutants).
- We want all the Mutants to clump tightly around their own mean.

### The Equation:
`Maximize: (Distance between Category Means)² / (Variation within Categories)`

LDA spins its line around until this equation produces the largest number possible! The resulting line is the **Linear Discriminant**.

---

## 3. Creating LD2 (Linear Discriminant 2)

If you have 3 categories (Normal, Mutant, Super-Mutant), squashing them onto a single 1D line might cause the middle category to get squished between the outer two.

To fix this, LDA creates **LD2**.
Just like PCA's PC2, the second Linear Discriminant is drawn to capture the remaining category separation, allowing you to plot a 2D graph!

*(Note: If you have `N` categories, LDA can create a maximum of `N - 1` Linear Discriminant axes).*

---

## Summary
- **PCA** looks for the most variation overall (Unsupervised).
- **LDA** looks for the axis that maximizes the separation between known groups while keeping the individuals inside those groups tightly clumped together (Supervised).
- Use **PCA** for general data exploration and cleaning.
- Use **LDA** when you already have categorized data and want to build a model or visualization that distinctly separates those categories!
