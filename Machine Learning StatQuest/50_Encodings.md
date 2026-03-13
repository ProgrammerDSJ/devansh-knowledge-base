# One-Hot, Label, Target and K-Fold Target Encoding, Clearly Explained!!!

## Source Information
- **Title:** One-Hot, Label, Target and K-Fold Target Encoding, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Data Formatting, Categorical Variables, ML Pipelines

---

## Overview

Most Machine Learning algorithms (like XGBoost, Neural Networks, or Linear Regression) only understand numbers. If you have a column with words (e.g., "Color: Red, Blue, Green"), you cannot feed it into an equation. You must **Encode** it first! 

---

## 1. Label Encoding (Ordinal Encoding)

**How it works:** You replace every text string with an integer counter.
- Red = `1`
- Blue = `2`
- Green = `3`

### The Problem:
This inherently tells the math algorithm that `Green (3)` is physically larger or "more important" than `Red (1)`. It implies that `Red + Blue = Green`. 

Unless your categories have a natural ranking (like "Small", "Medium", "Large"), **Never use Label Encoding for non-ordinal sets!** It will ruin the algorithm's math!

---

## 2. One-Hot Encoding (Dummy Variables)

**How it works:** You delete the "Color" column. You replace it with 3 entirely new Boolean columns containing `1` for Yes and `0` for No.
1. `Is_Red`
2. `Is_Blue`
3. `Is_Green`

*(If `Is_Red` is 1, the other two are 0).*

### The Problem:
If your category column is "Zip Code," there might be 40,000 unique zip codes in your dataset!
One-Hot Encoding will violently expand your spreadsheet from 10 columns into **40,010 columns**. This creates extreme memory constraints and makes trees excessively complex to build (The Curse of Dimensionality).

---

## 3. Target Encoding (Mean Encoding)

**How it works:** Instead of expanding columns or assigning random integers, Target Encoding creates a single new column that replaces the word with the **Mathematical Average of the Output Variable** for that specific category.

Imagine predicting **House Price**:
- Look at all the rows where Zip Code = `Beverly Hills`.
- The mean house price in Beverly Hills is `$2.5M`
- Replace the words "Beverly Hills" with the number `2500000`.

### Why is this brilliant?
1. It keeps the dataset small (only 1 column).
2. It intrinsically provides the mathematical algorithm with massive logical hints about the category's relationship to the final answer! Zip codes inherently scale properly with their true economic weight!

### The Problem: Data Leakage!
If you calculate the Mean using the entire dataset, you are giving the algorithm a cheat sheet to the final answers before the test even starts. This creates massive Overfitting.

---

## 4. K-Fold Target Encoding (The Perfection)

To fix the cheating problem of Data Leakage, we use the K-Fold method.

1. Divide the dataset into 5 Blocks.
2. To find the Beverly Hills mean for the rows inside Block 1, we calculate the average House Price of Beverly Hills using *ONLY the data from Blocks 2, 3, 4, and 5!*
3. We replace the words in Block 1 with that specific number.
4. To find the mean for Block 2, we calculate the average using *ONLY Blocks 1, 3, 4, and 5.*

This ensures that the assigned Target number is based on statistically valid population distributions, but no row ever receives a number that was calculated using its own final answer!

```mermaid
graph TD
    A[Words in Column] --> B{What Encoding to Use?}
    B -->|Has Natural Order| C[Label Encoding: 1, 2, 3]
    B -->|No Order, Few Categories| D[One-Hot Encoding: 0s and 1s]
    B -->|No Order, 100+ Categories| E[K-Fold Target Encoding: Group Means]
```

---

## Summary
- **Label Encoding** creates imaginary chronological orders (Bad for non-ordered items).
- **One-Hot Encoding** creates massive, ultra-wide datasets (Bad for high-cardinality).
- **Target Encoding** replaces the category with the Average Outcome of that category (Incredible for high-cardinality, but causes data leakage).
- **K-Fold Target Encoding** fixes the leakage by calculating the averages using out-of-fold data blocks!
