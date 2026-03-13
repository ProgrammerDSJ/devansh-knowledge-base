# StatQuest: Decision Trees, Part 2 - Feature Selection and Missing Data

## Source Information
- **Title:** StatQuest: Decision Trees, Part 2 - Feature Selection and Missing Data
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Continuous Data splits, Missing Data, Surrogate Splits

---

## Overview

In the previous video, we learned how to split a tree using Categorical data (Yes/No questions). But what if the data contains Continuous numerical variables (like Weight), or what if chunks of the data are missing entirely?

---

## 1. Splitting Continuous Data

Imagine our column isn't "Chest Pain (Yes/No)", but "Weight (grams)". How does the computer ask a Yes/No question for numbers?

### The Steps:
1. Sort the mice by Weight from lowest to highest.
2. Calculate the exact average weight between Mouse 1 and Mouse 2. (e.g., 2.5g)
3. Use that average as the split! `Is Weight < 2.5g?`
4. Calculate the Gini Impurity for that split.
5. Move down the list. Calculate the average between Mouse 2 and Mouse 3. (e.g., 3.1g)
6. Use that average as the split! `Is Weight < 3.1g?`
7. Calculate the Gini Impurity.

The computer aggressively tests the split point *between every single adjacent number* in the entire column. 
Whichever numeric cutoff value produces the lowest Gini Impurity becomes the official question used for the node! (e.g., `Weight < 12.55`)

---

## 2. Handling Missing Data (The Naive Way vs The Smart Way)

### The Naive Way
If a mouse's row says "Weight: N/A", Python's `scikit-learn` just completely drops that row from the entire training process. If your dataset has lots of `NaN` values, you lose massive amounts of training points.

### The Smart Way (Surrogate Splits)
In superior implementations (like R's `rpart`), the algorithm builds **Surrogate Splits**.

Let's say our Root Node says: `Is Blood Circulation Good?`
- Mouse 42 has an `N/A` for Blood Circulation.
- The computer doesn't know whether to route Mouse 42 left or right!

**The Fix:**
During training, the algorithm secretly kept track of the "Runner Up" splits.
Perhaps `Blocked Arteries = Yes` was completely correlated with `Blood Circulation = Bad`. 

If a mouse is missing Blood Circulation data, the tree automatically substitutes the surrogate question specifically for that one mouse! 
It asks: `Well, do you have Blocked Arteries?` and uses the answer to accurately route the mouse down the correct branch of the tree, allowing us to retain and utilize rows with missing data!

```mermaid
graph TD
    A{1. Is Blood Circulation Good?} -->|Data is Missing!| B{2. Surrogate: Are Arteries Blocked?}
    B -->|Yes| C[Route Left]
    B -->|No| D[Route Right]
    A -->|Data Exists| E[Route normally]
```

---

## Summary
- **Continuous Variables** are sorted, and the computer brute-forces a Yes/No threshold cutoff between every single unique number to find the lowest Impurity.
- **Missing Data** is terrifying for basic algorithms.
- **Surrogate Splits** fix missing data by secretly keeping track of highly correlated variables, substituting the question on the fly if the primary data point is `NaN`!
