# Logistic Regression Details Pt1: Coefficients

## Source Information
- **Title:** Logistic Regression Details Pt1: Coefficients
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Logistic Regression Equation, Log(Odds)

---

## Overview

This video explains the mathematical equation behind the S-curve in Logistic Regression, and how the coefficients work exactly like they do in Linear Regression, except they represent **Log(Odds)**.

---

## 1. The Linear Regression Equation vs Logistic Regression

**Linear Regression:**
`Y = Intercept + (Slope × X)`
- `Y` is the continuous prediction (like size).
- Result can be anywhere from -∞ to +∞.

**Logistic Regression Equation:**
`Log(Odds) = Intercept + (Slope × X)`

Wait, what? The equation is exactly the same! The only difference is that instead of `Y` being a continuous number like "Size", `Y` is the **Log(Odds)** of the event happening!

---

## 2. The Connection Between Log(Odds) and Probability

Remember: Log(Odds) can go from -∞ to +∞. But we want an S-curve that goes from 0 to 1 (Probability).

To get from the straight line `Log(Odds)` to the Probability `p`, we use the **Sigmoid Function** (rearranged from the Log(Odds) formula):

`Probability = e^(Log(Odds)) / (1 + e^(Log(Odds)))`

1. Calculate the straight-line Log(Odds) equation.
2. Plug that number into the exponent of `e`.
3. Boom! You have your Probability S-Curve!

```mermaid
graph LR
    A[X Variable: Weight] -->|Intercept + Slope*X| B[Log Odds Line: -∞ to ∞]
    B -->|Sigmoid Function| C[Probability S-Curve: 0 to 1]
```

---

## 3. Interpreting the Coefficients

### Continuous Variables
If the equation is: `Log(Odds of Disease) = -1.5 + (0.5 × Weight)`
- **Intercept (-1.5):** The Log(Odds) if Weight is 0.
- **Slope (0.5):** For every 1-unit increase in Weight, the Log(Odds) of the disease increases by 0.5.

### Categorical (Discrete) Variables
If the equation is: `Log(Odds of Disease) = 1.2 + (2.5 × Is_Mutant)`
- **Intercept (1.2):** The Log(Odds) for Normal mice (Is_Mutant = 0).
- **Coefficient (2.5):** The Log(Odds Ratio) between Mutant and Normal mice.

---

## Summary
- A Logistic Regression is literally just a Linear Regression straight line that predicts the **Log(Odds)** instead of standard numbers.
- We then squash that straight line into an S-curve between 0 and 1 using the Sigmoid Function to get **Probabilities**.
- The coefficients in the model tell you exactly how the Log(Odds) change when your variables change!
