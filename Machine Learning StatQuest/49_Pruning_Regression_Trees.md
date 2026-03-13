# How to Prune Regression Trees, Clearly Explained!!!

## Source Information
- **Title:** How to Prune Regression Trees, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Cost Complexity Pruning, Overfitting, Alpha Parameter

---

## Overview

A fully-grown Decision Tree that splits perfectly down to 1-sample leaves is guaranteed to **Overfit** the training data and perform terribly in the real world. We can solve this by limiting it at the beginning (`max_depth`), or by letting it grow massive and then cutting it back. This cutting process is called **Pruning**.

---

## 1. The Strategy: Cost Complexity Pruning

To prune a massive tree efficiently, we calculate a "Tree Score" using an equation incredibly similar to Ridge/Lasso Regularization!

`Tree Score = (Sum of Squared Residuals) + (alpha * T)`

- **SSR:** How badly the tree fits the training data. (A giant 1-sample tree has SSR=0).
- **T:** The total number of Leaf Nodes on the tree. (The size of the tree).
- **alpha (α):** A tuning penalty parameter that punishes the tree for having too many leaves!

---

## 2. Testing Sub-Trees (Weakest Link Pruning)

We don't just hack random branches off. We systematically find the "Weakest Links".

1. Look at the original massive tree (say, 20 leaves).
2. Calculate its Tree Score `(SSR + alpha*20)`. Let's pretend `alpha=10`. The score is `0 + 200 = 200`.
3. Now, we snip off the two lowest leaves, collapsing them into their parent node. This is a "Sub-tree" with 19 leaves.
4. Because we merged two leaves, the SSR goes up slightly (error increases). Say, `SSR = 5`.
5. Calculate the new Score: `5 + 10*19 = 195`.
6. **195 is smaller than 200!** The pruned tree has a better Cost-Complexity score than the massively overfit tree!

The computer methodically hacks off branches, testing the Score of every single possible sub-tree variation. Whichever specific, smaller tree results in the lowest score is designated as the champion for that specific `alpha` multiplier.

```mermaid
graph TD
    A[Massive Tree] -->|Prune Bottom Leaves| B(Sub-Tree 1)
    A -->|Prune Different Leaves| C(Sub-Tree 2)
    B -->|Calculate Cost: SSR + alpha*Leaves| D{Which Score is lowest?}
    C -->|Calculate Cost| D
    D --> E[Sub-Tree 2 wins for this Alpha!]
```

---

## 3. How to pick Alpha using Cross Validation

How do we actually know what the tuning parameter `alpha` should be? (If alpha is 0, we don't prune at all. If alpha is 1,000,000, we prune the entire tree down to a single stump).

Just like Ridge Regression `lambda`, we use **10-Fold Cross-Validation**!

1. Divide the training data into 10 blocks.
2. Build trees using 9 blocks, and test them on the 10th block.
3. Test a wide variety of `alphas` (0.01, 0.5, 1.0, 5.0).
4. For each alpha, find the best sub-tree on the training data, and then measure its SSR on the **Testing Block**.
5. Log the testing errors across all 10 folds.

We pick the `alpha` value that produced the lowest average Error across the testing folds!

---

## Summary
- An unconstrained Regression Tree captures imaginary patterns (Overfitting).
- **Cost Complexity Pruning** snips off branches and scores the result using `SSR + (alpha * Total Leaves)`.
- It finds the "Weakest Links" (splits that don't reduce SSR enough to justify their existence).
- We utilize **10-Fold Cross-Validation** to experiment and dial in the perfect `alpha` penalty!
