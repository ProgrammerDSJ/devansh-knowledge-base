# StatQuest: Random Forests Part 1 - Building, Using and Evaluating

## Source Information
- **Title:** StatQuest: Random Forests Part 1 - Building, Using and Evaluating
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Random Forests, Ensembles, Bootstrapping, Bagging

---

## Overview

Decision Trees are highly interpretable but infamous for being incredibly inaccurate. If you change even one single dot of data in the training set, the algorithm might draw a completely unrecognizable tree. They lack stability.

**Random Forests** combine the simplicity of decision trees with massive systemic flexibility, creating one of the most accurate machine learning algorithms in modern existence.

---

## 1. Bootstrapping (The Magic of the Forest)

We don't just build one tree. We build a massive forest of *hundreds* of trees.

To do this, we need hundreds of Datasets. But we only have 1 spreadsheet containing our Training Data!
**Solution: Bootstrapping.**

### How to Bootstrap a Dataset:
If your original training data has 500 rows of mice:
1. Blindly reach into the 500 rows and pick 1 mouse at random.
2. Write that mouse down on a new piece of paper (Dataset #2).
3. Put the mouse *back into the original dataset*.
4. Reach in and pick another mouse at random.
5. Repeat 500 times until Dataset #2 is full!

Because you replace the mice after picking them, Dataset #2 will have exact duplicates of certain mice, and it will entirely miss about 1/3rd of the original mice. This "mutated" dataset introduces natural variation!

---

## 2. Building the Trees (Subsetting Variables)

For every single Bootstrapped Dataset, we build a completely custom Decision Tree.

### The Twist:
When deciding how to split a Root Node, we normally calculate the Gini Impurity for EVERY single column (e.g., Weight, Age, Blood Pressure, Cholesterol).

In a Random Forest, **we force the computer to ignore most of the variables!**
- At every single step of the tree, the computer randomly selects 2 variables (e.g., Blood Pressure and Age) and is entirely *forbidden* from looking at Weight or Cholesterol.
- It calculates the Gini Impurity for the 2 allowed variables, and splits based on the winner.
- At the next internal node, it randomly selects 2 different variables and repeats.

*(Usually, the number of allowed variables is the Square Root of the total number of variables).*

---

## 3. Taking the Vote (Bagging)

We do this process 1,000 times until we have a Forest of 1,000 wildly unique Decision Trees. 
Because every tree saw slightly different data (Bootstrapping) and was artificially starved of variables (Random Selection), every tree is biased in its own completely unique way.

When a Mystery Mouse arrives:
- We run the mouse through Tree 1. It predicts "Heart Disease."
- We run the mouse through Tree 2. It predicts "Healthy."
- We run the mouse through all 1,000 trees.
- We tally up the results! (e.g., 812 Disease, 188 Healthy).
- **The Forest has spoken.** The final prediction is "Heart Disease!"

This process of **B**ootstrapping data and **Agg**regating the votes is called **Bagging**.

```mermaid
graph TD
    A[Original Data] --> B[Bootstrap 1000 Datasets]
    B --> C[Grow 1000 Unique Trees using limited variables]
    C --> D[Feed New Mouse into all 1000 Trees]
    D --> E[Tally the Votes!]
```

---

## 4. Evaluation (Out-of-Bag Error)

Remember how Bootstrapping leaves roughly 1/3rd of the original mice completely entirely untouched by each Tree?
Those leftovers are called the **Out-Of-Bag (OOB) Dataset**.

We don't even need to hold out Testing Data! We can evaluate every single Tree just by running its specific untouched OOB mice through it and seeing how well it predicted them!

Calculate the percentage of OOB mice that the Forest incorrectly predicted, and you have your **OOB Error Rate**! It automatically self-validates without requiring Cross-Validation!

---

## Summary
- A **Random Forest** consists of hundreds of wildly diverse Decision Trees.
- Diversity is created by **Bootstrapping** (mutating the dataset) and restricting exactly which **Variables** the tree is allowed to see at each split.
- The 1,000 Trees take a chaotic **Democratic Vote** to classify new data, erasing the individual flaws of any single Tree.
- It calculates its own accuracy automatically using **Out-Of-Bag (OOB) Error**.
