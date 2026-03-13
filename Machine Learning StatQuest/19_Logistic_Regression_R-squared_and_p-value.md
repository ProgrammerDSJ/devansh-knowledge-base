# Logistic Regression Details Pt 3: R-squared and p-value

## Source Information
- **Title:** Logistic Regression Details Pt 3: R-squared and p-value
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R-squared (McFadden's), p-values, Null Models

---

## Overview

How do we know if our Logistic Regression S-curve is actually doing a good job? In Linear Regression, we use R-squared and p-values. We do the exact same thing in Logistic Regression, but the calculations are a bit different.

---

## 1. The Null Model

Before we can evaluate our model, we need a baseline to compare it to. This is the **Null Model** (sometimes called the Intercept-Only Model).

### What is the Null Model?
- It ignores the internal variable (like Weight). 
- It represents the overall baseline probability.
- Example: If 4 out of 10 mice are Obese, the Null Model is simply a flat line predicting a 0.4 probability for *every* mouse, regardless of weight.

**Goal:** Does our fancy S-curve (the "Proposed Model") perform better than this dumb, flat line?

---

## 2. McFadden's Pseudo R-squared

Since Logistic Regression doesn't have "sums of squares," standard R-squared doesn't work. Instead, we use something called a "Pseudo R-squared." The most common one is **McFadden's Pseudo R-squared**.

It measures how much the Log-Likelihood *improved* when we moved from the Null Model to our Proposed Model.

### The Formula:
`R²_McFadden = [LL(Null) - LL(Proposed)] / LL(Null)`
*(Where LL = Total Log-Likelihood)*

- If our Suggested Model is terrible, its Log-Likelihood will be the same as the Null, so `R² = 0`.
- If our Suggested Model is perfect, the `R²` will approach `1`.

```mermaid
graph LR
    A[Null Model Log-Likelihood] --> B(Calculate the Difference)
    C[Proposed Model Log-Likelihood] --> B
    B --> D[Divide by Null Model]
    D --> E[McFadden's Pseudo R-squared]
```

---

## 3. Calculating the p-value

Now we need to know: Is the improvement (R²) statistically significant, or did we just get lucky?

We calculate a **p-value** using the **Likelihood Ratio Test (LRT)**.

### The LRT Metric:
`LRT = 2 * [ LL(Proposed) - LL(Null) ]`
Wait! Technically, Log-Likelihoods are negative numbers. So let's write it the way statisticians do:
`Chi-Square Value = 2 * [ LL(Proposed) - LL(Null) ]`

This value follows a **Chi-Square Distribution**!
- Degrees of Freedom = (Number of parameters in Proposed Model) - (Number of parameters in Null Model)
- We plot the value on the Chi-Square distribution to calculate the p-value.
- If `p < 0.05`, our S-curve is significantly better than playing random guesswork.

---

## Summary
- We compare our Logistic Model to a **Null Model** (a flat line based purely on the overall average).
- **R-squared (McFadden's pseudo R²)** tells us the *effect size* (how much better our model is compared to the null).
- **p-values** are calculated using the **Likelihood Ratio Test**, which maps the difference in Log-Likelihoods onto a Chi-Square distribution.
