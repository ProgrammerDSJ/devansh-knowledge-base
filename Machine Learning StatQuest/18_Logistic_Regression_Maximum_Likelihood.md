# Logistic Regression Details Pt 2: Maximum Likelihood

## Source Information
- **Title:** Logistic Regression Details Pt 2: Maximum Likelihood
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Maximum Likelihood, Fitting Curves

---

## Overview

In Linear Regression, we find the best-fitting line by minimizing the sum of squared residuals (Least Squares). However, in Logistic Regression, we can't use Least Squares. Instead, we use **Maximum Likelihood**.

---

## 1. Why Not Least Squares?

If we tried to use Least Squares on an S-curve with discrete 0 or 1 data points, the math produces local minimums. If a computer tries to find the best curve using Gradient Descent on Least Squares for Logistic Regression, it will get stuck in a "valley" (local minimum) and never find the true best fit (global minimum).

---

## 2. The Concept of Maximum Likelihood

We want to find an S-curve that makes our observed data "maximally likely." 

### Step-by-Step Process:

**1. Project Data onto the Curve:**
- We project our observed data points (which are either y=0 or y=1) onto our candidate S-curve.
- This gives us the **probability** of that specific data point happening according to the curve.

**2. Calculate the Likelihood of the Data:**
- If the mouse is Obese (y=1), we want a high probability. (e.g., The curve says p=0.9).
- If the mouse is Not Obese (y=0), we want a low probability (e.g., The curve says p=0.1). 
- Wait! For the Not Obese mice, the "likelihood" of that happening is actually `(1 - p)`. So if p=0.1, the likelihood of them NOT being obese is 0.9.

**3. Multiply Them All Together:**
To find the total likelihood of observing ALL our data together, we multiply the individual likelihoods of every single data point.
`Total Likelihood = L(mouse1) × L(mouse2) × L(mouse3) ... `

```mermaid
graph TD
    A[Start with random curve] --> B[Calculate likelihood for every point]
    B --> C[Multiply all likelihoods to get Total]
    C --> D[Shift curve slightly]
    D --> E{Is Total Likelihood higher?}
    E -->|Yes| B
    E -->|No| F[We found the Maximum Likelihood!]
```

---

## 3. Log-Likelihood (The Computational Trick)

Multiplying a bunch of tiny probabilities (like 0.1 × 0.5 × 0.2 × 0.01) creates microscopic numbers that computers struggle to calculate (underflow).

### The Fix:
We take the **Log** of the likelihoods!
Because of the mathematical properties of Logs, multiplying probabilities becomes **Adding** Log-Probabilities.

`Total Log-Likelihood = Log(L(mouse1)) + Log(L(mouse2)) + ...`

This is much easier for a computer algorithms to handle! When the computer finds the curve that generates the highest (maximum) Total Log-Likelihood, it has finished fitting the model.

---

## Summary
- Logistic regression uses **Maximum Likelihood** to fit the S-curve.
- It calculates the probability of our dataset occurring given a specific curve.
- It shifts the curve around until that probability is at its maximum peak.
- Under the hood, computers use the **Sum of the Log-Likelihoods** to avoid math errors with tiny numbers.
