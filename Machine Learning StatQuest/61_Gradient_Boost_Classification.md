# Gradient Boost Part 3 (of 4): Classification

## Source Information
- **Title:** Gradient Boost Part 3 (of 4): Classification
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Gradient Boosting, Classification, Log-Odds

---

## Overview

Gradient Boost for Classification works identically to Gradient Boost for Regression, with one massive exception: We must use **Log-Odds** to handle the math instead of standard Continuous Values.

---

## 1. The Initial Baseline Prediction

Imagine we are predicting if someone "Loves Troll 2" (Yes = 1, No = 0).

In Regression, our Baseline prediction was the arithmetic Mean (`15mg`).
In Classification, our Baseline prediction is the **Log(Odds)** of the entire dataset.

- If 4 people Love the movie, and 2 people Hate it.
- **Odds:** 4 / 2 = 2.0
- **Log(Odds):** `ln(2.0) = 0.69`

The starting Leaf Node Baseline for every single person is `0.69`.

---

## 2. Converting the Baseline to Probability

To calculate our Residual Errors, we can't subtract `0.69` from `1` or `0`. They aren't on the same scale! 
We must convert the `Log(Odds)` into a **Probability** between 0 and 1.

Using the Sigmoid Function:
`Probability = e^(0.69) / (1 + e^(0.69))`
= **0.67 (or 67%)**

So our baseline model thinks there is a 67% chance that *anyone* loves the movie!

---

## 3. Calculating the Residuals

Since our predicted Probability is `0.67`, we subtract it from the actual Truth value (`1` or `0`).

- **Person 1 (Loves it = 1):** `1 - 0.67 = +0.33`
- **Person 2 (Hates it = 0):** `0 - 0.67 = -0.67`

We build our first Decision Tree intentionally trying to predict these exact Residual amounts (`+0.33` or `-0.67`)!

---

## 4. The Mathematical Transformation (Leaf Values)

In Regression, the Output value of the Leaf on the new Tree was just the Average of the Residuals. 
But we are dealing with Probabilities and Log(Odds). The math doesn't simplify that cleanly.

We must use a complex transformation formula to convert the Residuals *back* into a Log(Odds) number so we can add it to the Baseline `0.69`!

### The Transformation Formula:
`Output Value = (Sum of Residuals in the Leaf) / [ Sum of (Previous Probability * (1 - Previous Probability)) ]`

Once we use that formula to get the specific number for the Leaf, we multiply it by the **Learning Rate**, and add it to our Baseline Log(Odds)! 

*(e.g., `New Log Odds = 0.69 + (0.1 * 1.4) = 0.83`)*.

```mermaid
graph TD
    A[Baseline = LogOdds of Dataset] --> B[Convert to Probability]
    B --> C[Calculate Residuals Truth - Prob]
    C --> D[Build Tree to Predict Residuals]
    D --> E[Transform Tree Leaves back to LogOdds]
    E --> F[Add transformed leaf 0.1 to the Original Baseline!]
    F --> G[Loop!]
```

---

## Summary
- Gradient Boost Classification uses **Log(Odds)** as its underlying continuous math metric.
- It starts by finding the **Baseline Log(Odds)** of the dataset.
- It converts it to **Probability** using the Sigmoid curve so it can calculate Residuals from 0 and 1.
- It builds a Tree to predict the Residuals.
- It transforms the Leaf numbers *back* into Log(Odds) to add them to the Baseline!
