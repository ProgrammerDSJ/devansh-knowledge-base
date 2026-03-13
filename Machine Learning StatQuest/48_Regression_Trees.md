# Regression Trees, Clearly Explained!!!

## Source Information
- **Title:** Regression Trees, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Regression, Drug Dosages, SSR

---

## Overview

**Classification Trees** predict discrete categories (e.g., "Malignant" vs "Benign").
**Regression Trees** predict continuous numbers (e.g., "Predicted Drug dosage: 14.5mg"). 

Because we are predicting continuous numbers, we can no longer use Gini Impurity to calculate our splits. We must fundamentally alter the math!

---

## 1. The Structure of a Regression Tree

A Regression Tree looks identical to a standard Decision Tree: It is a flowchart of Yes/No questions.
However, if you look at the **Leaf Nodes** at the bottom, they do not contain categories like "Dog" or "Cat". They contain continuous numbers representing the final predicted output.

- Example Leaf 1: `Dosage = 15.5`
- Example Leaf 2: `Dosage = 22.1`

### How does it know that number?
The number in the Leaf Node is simply the **Average Mean** of all the individual Training Data points that ended up in that leaf during the training process!

---

## 2. Choosing the Splitting Cutoff (Instead of Gini)

How does the computer decide where to split the Root Node?
Instead of Gini Impurity, we use the **Sum of Squared Residuals (SSR)**.

Imagine we are predicting Drug Dosage using Age.
1. Sort the patients by Age.
2. Find the average age between Patient 1 and Patient 2. Let's say it's `Age = 14`.
3. Propose the split: `Is Age < 14?`

**Calculating the Error for `Age < 14`:**
1. Send all patients younger than 14 to the Left Leaf. Send the rest to the Right Leaf.
2. Calculate the **Mean Drug Dosage** of the patients in the Left Leaf.
3. Calculate the **Mean Drug Dosage** of the patients in the Right Leaf.
4. Measure the vertical distance (residual) from every single patient's true dosage to the calculated Mean of their respective leaf.
5. Square those distances and add them all up. This is the **SSR**!

```mermaid
graph TD
    A[Propose Cutoff: Age < 14] --> B[Calculate Mean of Left Group]
    A --> C[Calculate Mean of Right Group]
    B --> D[Calculate Left SSR]
    C --> E[Calculate Right SSR]
    D --> F[Total SSR = Left + Right]
```

### The Winning Split:
The computer repeats this brute-force process for the cutoff point between every single age in the dataset! 
The specific age cutoff that produces the **Lowest Total SSR (Smallest amount of error)** officially wins and is permanently coded as the splitting question!

---

## 3. When does a Regression Tree stop growing?

If you don't limit the tree, it will keep splitting until every single Leaf Node contains exactly 1 person.
- If the Leaf contains 1 person, the Mean of the Leaf identically equals that single person.
- The Sum of Squared Residuals for the entire tree will be exactly `0.0`.
- The Training Dataset is perfectly fit!

However, **it will fail catastrophically on new testing data.** (High Variance / Extreme Overfitting).

### Stopping Limit:
To prevent this, we set a `min_samples_leaf` limit.
We tell the algorithm: "You are not allowed to split a node into two if it results in a leaf containing less than 10 people."
This forces the tree to generalize, grouping 10 people together and outputting their combined Mean Average!

---

## Summary
- **Regression Trees** predict continuous numerical values.
- The outcome in the leaf node is the **Mean Average** of the training data that landed there.
- Instead of using Gini Impurity to find splits, Regression Trees find the cutoff that generates the Lowest **Sum of Squared Residuals (SSR)**.
- You must use minimum-sample limits to prevent the tree from overfitting the dataset to perfectly equal 0 error!
