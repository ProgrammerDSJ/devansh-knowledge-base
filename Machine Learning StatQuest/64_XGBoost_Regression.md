# XGBoost Part 1 (of 4): Regression

## Source Information
- **Title:** XGBoost Part 1 (of 4): Regression
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** XGBoost, eXtreme Gradient Boosting, Similarity Scores

---

## Overview

**XGBoost** (eXtreme Gradient Boosting) is arguably the most famous and successful Machine Learning algorithm of the modern era. It repeatedly crushes Kaggle competitions. It is an evolution of standard Gradient Boosting, redesigned from the ground up to be blisteringly fast and massively optimized.

---

## 1. The Core Idea

Just like standard Gradient Boost, XGBoost builds a sequence of small Decision Trees, where each new tree tries to predict the **Residual Errors** made by the previous tree. 

It starts with an initial baseline prediction. Unlike standard Gradient Boost (which uses the Mean), XGBoost's default baseline prediction is **0.5**. Always! Regardless of whether it's Regression or Classification, it just starts at 0.5 and calculates the Residuals from there.

---

## 2. Building an XGBoost Tree (The Similarity Score)

Standard Decision Trees use Gini Impurity or Variance to figure out how to split the nodes. 
XGBoost tosses that out entirely and invents its own custom math metric called the **Similarity Score**.

### The Similarity Score Formula
`Similarity = (Sum of Residuals)² / (Number of Residuals + λ)` 

*(Note: `λ` [Lambda] is a Regularization penalty parameter, exactly like what we saw in Ridge Regression!)*

### Step 1: Calculate the Root Node Score
1. Look at all the Residuals inside the Root node.
2. Sum them up, square them, and divide by the count + Lambda.

### Step 2: Propose cutoffs and Splitting
1. Just like standard trees, propose a cutoff: `Does Mouse Weight < 12g?`
2. Send the residuals Left and Right.
3. Calculate the Similarity Score for the **Left Node**.
4. Calculate the Similarity Score for the **Right Node**.

---

## 3. Evaluating the Split (The Gain)

How do we decide if a split was actually good? We calculate the **Gain**.

`Gain = (Left Node Similarity) + (Right Node Similarity) - (Root Node Similarity)`

**The Rules of Gain:**
- The computer tests every single possible cutoff for every single variable!
- Whichever cutoff produces the **Largest Gain** is locked in as the absolute best split!
- The algorithm repeats this process for the leaf nodes until it hits `max_depth` (default is usually 6 levels deep).

---

## 4. Pruning the Tree (Gamma)

Once an XGBoost tree is fully grown, it aggressively prunes itself from the bottom up using another parameter called **Gamma (γ)**.

- We start at the absolute lowest internal split on the tree.
- We look at its `Gain`.
- We subtract `Gamma` from the `Gain`.

### The Pruning Rule:
- If `Gain - Gamma` is an **Negative Number**, the split was practically useless. We literally snip the branch off, destroying those two leaves!
- If `Gain - Gamma` is a **Positive Number**, we keep the split permanently!

Once a split is kept, XGBoost immediately stops pruning that specific branch structure! It stops moving upwards. 
*(Wait... what if the split just above it had negative Gain? Too bad! It doesn't check. It assumes the branch is validated).*

```mermaid
graph TD
    A[Calculate Similarity Score] --> B[Test 1000 Splits]
    B --> C[Calculate Gain for each Split]
    C --> D[Lock in Highest Gain Split]
    D --> E[Grow Tree to Max Depth 6]
    E --> F{Is Lowest Leaf Gain > Gamma?}
    F -->|No| G[Snip Branch! Move Up]
    F -->|Yes| H[Keep Branch permanently! Stop pruning]
```

---

## Summary
- **XGBoost** is optimized Gradient Boosting.
- It determines splits using a custom metric called the **Similarity Score**.
- It evaluates splits by calculating **Gain** (Left + Right - Root).
- It prevents overfitting via aggressively pruning the tree from the bottom up based on a `Gamma` threshold.
