# Deviance Residuals

## Source Information
- **Title:** Deviance Residuals
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Deviance, Residuals, Model Fit Evaluation

---

## Overview

We previously learned about "Deviance" as a metric to measure the entire Logistic Regression model against a perfectly saturated model. But what if we want to know how badly a *single specific data point* deviates from the model? We calculate its **Deviance Residual**.

---

## 1. What is a Deviance Residual?

In Linear Regression, a **residual** is simply the vertical distance between a data point and the best-fit line.  
`Residual = Actual(Y) - Predicted(Y)`

In Logistic Regression, the probability is bounded between 0 and 1, so simple subtraction doesn't create normally distributed residuals. Instead, we use the **Deviance** formula on every single data point individually!

### The Formula per point:
`Point Deviance = -2 × Log-Likelihood of that specific point`

To turn this into a **Residual** (which needs to be positive or negative):
- If the point is `y=1` (e.g., Obese), the residual is **Positive**.
- If the point is `y=0` (e.g., Not Obese), the residual is **Negative**.

`Deviance Residual = Sign × sqrt(Point Deviance)`

---

## 2. Why Calculate Deviance Residuals?

Deviance Residuals act identically to standard Linear Residuals. 
We can use them to find **Outliers** and test whether the Logistic Model is actually appropriate for the data!

### Plotting Them
If you plot the Deviance Residuals against the predicted values (or the X variables), you hope to see random noise.

```mermaid
graph LR
    A[Calculate Deviance Residuals] --> B[Plot on a graph vs Predicted]
    B --> C{What does it look like?}
    C -->|Random Cloud| D[Model is Good! No hidden relationships.]
    C -->|Distinct Pattern or U-shape| E[Model is Bad! Missing a variable or needs polynomial feature!]
    C -->|One point is way far away| F[You found an Outlier!]
```

---

## 3. The Deviance Residual Output in R

When you run `summary(glm_model)` in R, the very first thing it prints is:
**Deviance Residuals:** Min | 1Q | Median | 3Q | Max

### How to interpret this summary:
- **Median:** Should ideally be very close to `0`. If not, your model is skewed.
- **Min and Max:** If the absolute values of Min and Max are relatively similar (e.g., Min is -2.1, Max is +2.3), the residuals are nicely balanced.
- If the absolute value of the Max is significantly larger than the Min (e.g., +4.0 vs -1.5), you have extreme outliers pulling your model.

---

## Summary
- A **Deviance Residual** tells us how much a single point disagrees with the S-curve prediction.
- It uses the Log-Likelihood of that single point to calculate an equivalent "vertical distance".
- It is positive if the true value is 1, and negative if the true value is 0.
- They are used to check for model validity, missing variables, and extreme outliers.
