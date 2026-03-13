# Using Linear Models for t-tests and ANOVA, Clearly Explained!!!

## Source Information
- **Title:** Using Linear Models for t-tests and ANOVA, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Linear Models, t-tests, ANOVA

---

## Overview

A huge secret in statistics is that **Linear Regression, t-tests, and ANOVA are all the exact same thing!** They are all just variations of **Linear Models**.

---

## 1. Linear Regression (Quick Recap)
When we measure weight and size, we can fit a line using Linear Regression.
`Size = (Y-Intercept) + (Slope × Weight)`

We use a continuous variable (Weight) on the X-axis.

## 2. t-tests as Linear Models

What if we want to compare the size of Normal Mice vs. Mutant Mice? Traditional statistics scream "t-test!". But we can just use a Linear Model.

### How it works:
- Instead of "Weight" (continuous), our X-axis is "Mouse Type" (discrete category).
- We set **Normal Mouse = 0** and **Mutant Mouse = 1**.

The equation becomes:  
`Size = (Y-Intercept) + (Slope × Mouse Type)`

### The Magic:
If Mouse Type = 0 (Normal):
`Size = (Y-Intercept) + (Slope × 0) = Y-Intercept`
*(So the Y-Intercept is just the mean size of Normal mice!)*

If Mouse Type = 1 (Mutant):
`Size = (Y-Intercept) + (Slope × 1)`
*(Since Y-intercept is the Normal mean, the Slope is just the **difference in means** between Mutant and Normal mice!)*

**Therefore: The p-value for the Slope in this regression is EXACTLY the same as the p-value from a t-test!**

---

## 3. ANOVA as a Linear Model

What if we have 3 categories? Normal, Mutant, and Super Mutant? Now traditional statistics say to use **ANOVA**. But again, it's just a Linear Model.

### The Problem with 0, 1, 2
We can't just code Normal=0, Mutant=1, Super Mutant=2 in a single equation because that forces the steps to be mathematically equal. 

### The Solution: Dummy Variables
We create multiple boolean (0 or 1) variables:
1. `Is_Mutant` (1 if yes, 0 if no)
2. `Is_Super_Mutant` (1 if yes, 0 if no)

*(Note: If both are 0, it means it's a Normal mouse. We don't need a third variable. This is called the Reference category).*

The equation becomes:  
`Size = (Y-Intercept) + (Slope₁ × Is_Mutant) + (Slope₂ × Is_Super_Mutant)`

### Breaking it down:
- **Normal Mouse:** (both are 0) → `Size = Y-Intercept` (Mean of Normal mice)
- **Mutant Mouse:** (1, 0) → `Size = Y-Intercept + Slope₁` (Slope₁ is the difference between Mutant and Normal)
- **Super Mutant:** (0, 1) → `Size = Y-Intercept + Slope₂` (Slope₂ is the difference between Super Mutant and Normal)

**The p-value for the overall model (the F-test) is EXACTLY the same as the p-value from an ANOVA!**

---

## Visualizing the Connection

| Statistical Test | Data Type on X-axis | Mathematical Framework |
|------------------|---------------------|------------------------|
| Linear Regression| Continuous (Numbers)| Linear Model |
| t-test           | Categorical (2 groups)| Linear Model |
| ANOVA            | Categorical (3+ groups)| Linear Model |
| ANCOVA           | Mix of Both         | Linear Model |

```mermaid
graph TD
    A[Linear Models]
    A --> B(Linear Regression)
    A --> C(t-tests)
    A --> D(ANOVA)
    B --> E[Continuous X]
    C --> F[Binary Categorical X]
    D --> G[Multiple Categorical X]
```

---

## Conclusion
You don't need to memorize a million different tests. If you understand how a **Linear Model** works, you understand regression, t-tests, and ANOVA. It's all the same math under the hood!
