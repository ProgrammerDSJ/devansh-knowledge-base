# Decision and Classification Trees, Clearly Explained!!!

## Source Information
- **Title:** Decision and Classification Trees, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification, Decision Trees, Gini Impurity

---

## Overview

A **Decision Tree** is a flowchart-like structure used for Classification or Regression. It predicts outcomes by asking a series of Yes/No questions. It is the fundamental building block for advanced algorithms like Random Forests and XGBoost.

---

## 1. The Geometry of a Tree

- **Root Node:** The very top of the tree. Represents the entire dataset before any splits.
- **Internal Nodes:** Nodes that have arrows pointing to them, and arrows pointing away from them. (The questions).
- **Leaf Nodes:** The bottom of the tree. These nodes only have arrows pointing *to* them. (The final predicted outcome).

---

## 2. How to Build the Tree (Finding the Root)

Imagine training data predicting whether someone has Heart Disease.
We have 3 columns of data to choose our first question from:
- Chest Pain (Yes/No)
- Good Blood Circulation (Yes/No)
- Blocked Arteries (Yes/No)

How do we decide which of these three variables gets to be the **Root Node** at the very top of the tree?

**We test all of them!**
1. We split the entire dataset purely based on "Chest Pain".
2. On the Left Leaf (Chest Pain = Yes), we count how many actually had Heart Disease. (e.g., 105 Yes, 39 No).
3. On the Right Leaf (Chest Pain = No), we count them again. (e.g., 34 Yes, 125 No).

If a split perfectly categorized the data (100% Yes on left, 100% No on right), it is considered **Pure**.
If the split is a jumbled mix, it is considered **Impure**.

We calculate the exact mathematical impurity of this split using **Gini Impurity**.

---

## 3. Gini Impurity (The Math)

The formula for the Gini Impurity of a single leaf node is:
`1 - (Probability of Yes)² - (Probability of No)²`

### Example: Left Leaf (105 Yes, 39 No)
- Total Patients: 144
- Probability of Yes: 105 / 144 = 0.73
- Probability of No: 39 / 144 = 0.27
- Gini calculation: `1 - (0.73² + 0.27²)` = `0.395`

We calculate the Gini for the Right Leaf as well, and find the **Weighted Average** of the two leaves. This gives us the Total Gini Score for the "Chest Pain" split!

---

## 4. Building the Rest of the Tree

1. We calculate the Gini Score for Chest Pain.
2. We calculate the Gini Score for Blood Circulation.
3. We calculate the Gini Score for Blocked Arteries.

The variable that produces the **Lowest Gini Score (Lowest Impurity)** wins and officially becomes the **Root Node**!

`Winner = Good Blood Circulation!`

Now we repeat the process. Look at the people in the "Left Heart Circulation" bucket. Test "Chest Pain" and "Blocked Arteries" on *only* those people. Whichever produces the lowest Gini Score becomes the next internal node!

```mermaid
graph TD
    A{Good Blood Circulation?} -->|Yes| B{Blocked Arteries?}
    A -->|No| C{Chest Pain?}
    B -->|Yes| D[Leaf: Heart Disease]
    B -->|No| E[Leaf: Healthy]
    C -->|Yes| F[Leaf: Heart Disease]
    C -->|No| G[Leaf: Healthy]
```

### When do we stop?
The algorithm stops splitting when a leaf node contains 100% of the same category (Perfectly Pure!), or when we hit a preset parameter like `max_depth` (to prevent overfitting to the training data).

---

## Summary
- **Decision Trees** predict outcomes by routing data through Yes/No questions.
- The computer decides which questions to ask by calculating **Gini Impurity**.
- It tests every variable, and the variable that best neatly separates the data into distinct piles (Lowest Gini) is chosen for the split.
- It recurses down the tree until reaching a pure stopping point!
