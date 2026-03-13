# XGBoost Part 2 (of 4): Classification

## Source Information
- **Title:** XGBoost Part 2 (of 4): Classification
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification, Probabilities, XGBoost Similarities

---

## Overview

Predicting discrete categories (like "Loves Troll 2" or "Hates Troll 2") using XGBoost requires almost identical steps as XGBoost Regression. The only difference is that we must mathematically alter the **Similarity Score** denominator to handle Probabilities!

---

## 1. The Starting Baseline

Just like Regression, XGBoost Classification starts with a default Baseline Prediction of **0.5**.
- This means the algorithm initially guesses that *every single person* has exactly a 50% chance of loving Troll 2.

We calculate our Residuals based on that 0.5 guess:
- Person 1 Loves it (1). Residual: `1 - 0.5 = +0.5`
- Person 2 Hates it (0). Residual: `0 - 0.5 = -0.5`

---

## 2. The Classification Similarity Score

In XGBoost Regression, the Similarity Score was:
`(Sum of Residuals)² / (Number of Residuals + λ)`

In XGBoost Classification, since we are dealing with Probabilities and the Sigmoid Curve, the denominator mathematically changes to represent the shape of a Probability Curve.

### The New Formula:
`Similarity = (Sum of Residuals)² / [ Sum of (Previous Probability * (1 - Previous Probability)) + λ ]`

Wait... that denominator looks identical to the math trick we used for the output leaf values in Standard Gradient Boost Classification using the Taylor Series Parabola! That's exactly where it comes from!

---

## 3. Building the Initial Tree

Now that we have the new Similarity Equation, the rest of the algorithm is a 1:1 carbon copy of XGBoost Regression.

1. Test a cutoff limit (e.g., `Does Age < 30?`)
2. Send residual patients left and right.
3. Calculate the Similarity Score for the Left leaf using the Probability denominator.
4. Calculate the Similarity Score for the Right leaf.
5. Calculate the **Gain**! (`Left + Right - Root`).
6. Select the cutoff with the highest Gain, and grow the tree to `max_depth`.
7. Prune the tree from the bottom up using `Gamma`!

---

## 4. Converting Leaves to Output Predictions

When the Tree is completely built, the final numbers sitting in the leaf nodes are literally just the final "Similarity Scores". We can't just slap a "Similarity Score" onto our 0.5 Probability Baseline prediction.

We must convert the Leaf Similarities into an **Output Value**.
The formula to convert the leaf is essentially identical to the Similarity Score, just without the "Squared" on top!

`Output Value = (Sum of Residuals) / [ Sum( Prob * (1 - Prob) ) + λ ]`

### Taking the Final Step!
We calculate the Final Prediction utilizing the same Log-Odds strategy from Standard Gradient Boost.

**Step 1:** Convert the starting 0.5 Baseline Probability into Log-Odds. (The Log Odds of 0.5 is exactly `0`!).
**Step 2:** Add the Output Value of the new Tree, multiplied by the Learning Rate `eta` (XGBoost's term for Learning Rate, usually 0.3).

`New Prediction (Log-Odds) = 0 + (0.3 * Output_Value)`
`New Prediction (Probability) = e^(New Prediction) / (1 + e^(New Prediction))`

We calculate the NEW Residuals using this updated Probability, and we repeat everything for Tree #2!

```mermaid
graph TD
    A[Start with Baseline 0.5 Prob] --> B[Calculate Residuals]
    B --> C[Use Classification Similarity Formula to calculate Gain and build Tree]
    C --> D[Convert Leaf Similarities into Output Values]
    D --> E[Convert Baseline Prob to Log(Odds)]
    E --> F[Add Output Values * Learning Rate to Log(Odds)]
    F --> G[Convert Log(Odds) BACK to Probabilities using Sigmoid]
    G --> H[Repeat 100 times!]
```

---

## Summary
- **XGBoost Classification** uses `0.5` as its default starting probability.
- The `Similarity Score` equation denominator changes to mathematically handle probabilities `Sum( P * (1-P) )`.
- Trees are built, evaluated, and pruned exactly identically to Regression Trees.
- Leaf outputs are calculated, added to the Baseline Log-Odds, and run through the Sigmoid function to generate the predictions for the next tree!
