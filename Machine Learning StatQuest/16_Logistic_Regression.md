# StatQuest: Logistic Regression

## Source Information
- **Title:** StatQuest: Logistic Regression
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification, Logistic Regression, S-Curve

---

## Overview

Unlike Linear Regression which predicts continuous continuous numbers (like weight), **Logistic Regression** predicts categorical answers (like Yes/No, True/False, Obese/Not Obese).

---

## 1. The Problem with Linear Regression for Classification

Imagine we have mice data:
- **X-axis:** Weight (Continuous)
- **Y-axis:** Obese? (Discrete: 0 = No, 1 = Yes)

If we try to fit a straight line (Linear Regression) to this data:
1. The line goes below 0 and above 1. (What does it mean to be -0.2 obese, or 1.5 obese?)
2. A straight line is terrible at answering True/False questions.

---

## 2. The Solution: The S-Curve (Sigmoid)

Instead of fitting a straight line, Logistic Regression fits an **S-shaped curve** that goes from 0 to 1.

```mermaid
graph TD
    A[Linear Regression] -->|Straight Line| B(Predicts Values: -∞ to ∞)
    C[Logistic Regression] -->|S-curve| D(Predicts Probabilities: 0 to 1)
```

### How it works:
- The S-curve tells you the **Probability** that a mouse is Obese based on its weight.
- If a mouse weighs a certain amount, the curve might output `0.8`.
- This means there is an 80% chance the mouse is obese, and a 20% chance it is not.

---

## 3. Making Classifications

Once we have the probability, we can make a classification!
Usually, the cutoff is 0.5 (50%).

- Probability > 50%? We classify the mouse as **Obese**.
- Probability < 50%? We classify the mouse as **Not Obese**.

---

## 4. Multiple Independent Variables

Just like Multiple Regression, Logistic Regression can handle multiple variables at once!
We can predict Obesity using:
1. Weight (Continuous)
2. Age (Continuous)
3. Genotype (Discrete)
4. Astrological Sign (Discrete - though maybe not useful!)

It can handle a mix of continuous and discrete data to generate the final S-curve probability.

---

## 5. Testing the Fit with Maximum Likelihood

In Linear Regression, we fit the line using **Least Squares** (minimizing the sum of squared distances).  
In Logistic Regression, we fit the S-curve using **Maximum Likelihood**.

*(The exact math of Maximum Likelihood is covered in part 2, but the basic idea is that we pick the curve that maximizes the likelihood of observing our actual data).*

---

## Summary
- Logistic Regression is used for **Classification** (predicting discrete categories).
- It uses an **S-curve** instead of a straight line.
- The Y-axis represents the **Probability** of an event happening.
- You can use both continuous and discrete variables to make predictions.
- It is fit using **Maximum Likelihood**.
