# Regularization Part 1: Ridge (L2) Regression

## Source Information
- **Title:** Regularization Part 1: Ridge (L2) Regression
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Regularization, Ridge Regression, Overfitting, Penalty Terms

---

## Overview

Ridge Regression is a powerful variation of Linear Regression designed to solve a massive problem: **Overfitting** due to having too few data points or highly correlated variables.

---

## 1. The Problem with Least Squares (Overfitting)

In standard Linear Regression, we minimize the Sum of Squared Residuals (Least Squares). 
If we want to predict "Mouse Size" using "Mouse Weight":

### The 2-Data-Point Problem:
If we only have 2 data points (Testing Data) to train our model, standard Linear Regression simply draws a perfect line connecting those two dots. 

- **Training Sum of Squares = 0**
- It fit our training data perfectly!

### The Disaster on New Data:
When we get a 3rd mouse (Testing Data) to verify our model, we often find that our perfect line was completely wrong. It predicted a gigantic mouse!

The model had **High Variance** (it overfitted the training data).

---

## 2. The Solution: Ridge Regression (L2 Penalty)

**Ridge Regression** introduces a small amount of Bias to the model in order to get a huge drop in Variance. It intentionally makes the Training fit *slightly worse* so that it performs *much better* on New Data.

### How? The Ridge Penalty!
Standard equation to minimize:
`Minimize: Sum of Squared Residuals`

Ridge equation to minimize:
`Minimize: Sum of Squared Residuals + λ * (Slope²)`

### Breaking down the Penalty Term `λ * (Slope²)`
- Because `(Slope²)` is added to the penalty, the only way the computer can minimize the total number is to make the Slope *smaller*.
- Ridge regression pulls the slope of the line closer to 0 (flatter).
- A perfectly steep connected-the-dots line has a huge slope, getting a huge penalty.
- The slightly flatter Ridge Regression line doesn't connect the two dots perfectly, but its slope is smaller, reducing the total penalty score.

```mermaid
graph TD
    A[Standard Regression] -->|Connects dots perfectly| B(Steep Slope = High Variance)
    C[Ridge Regression] -->|Penalty reduces slope| D(Flatter Line = Lower Variance)
    B --> E[Terrible on test data]
    D --> F[Great on test data!]
```

---

## 3. What is Lambda `λ`?

`λ` (Lambda) is a tuning parameter that decides how heavily to penalize the slope.

- **If λ = 0 :** The penalty is `0 * Slope² = 0`. This is just standard Linear Regression!
- **If λ is large:** The penalty is massive. The slope gets squished closer and closer to exactly 0 (which is just a flat line representing the mean).

**How do we pick Lambda?**
We use **Cross-Validation**! We try 10-fold cross validation on a bunch of different values for lambda and pick the one with the lowest error.

---

## 4. Multi-Dimensional Protection!

Ridge really shines when we have tons of parameters! (e.g. Size = Weight + Diet + Age + Astrological Sign).

`Ridge Penalty = λ * (Slope_Weight² + Slope_Diet² + Slope_Age² ...)`

### Why is this good?
If two variables are highly correlated (e.g., Weight and BMI), Standard Regression might assign a massive positive slope to Weight and a massive negative slope to BMI to cancel each other out, making the math unstable. 

Because Ridge regression penalizes the sum of *squared* slopes, having two extreme slopes incurs a mammoth penalty. Ridge will shrink both of those redundant slopes toward 0, making the model infinitely more stable!

---

## Summary
- **Ridge Regression (L2)** prevents overfitting on training data by adding a penalty.
- The penalty is `λ * (Sum of Squared Slopes)`.
- It shrinks parameters (slopes) toward 0, making them less sensitive to individual data points.
- You find the optimal `λ` using cross-validation.
