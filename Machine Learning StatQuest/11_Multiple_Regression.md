# Multiple Regression, Clearly Explained!!!

## Source Information
- **Title:** Multiple Regression, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Linear Models, Multiple Regression, R-squared, P-values

---

## Overview

Multiple Regression is an extension of simple linear regression. Instead of predicting a variable based on **one** other variable (like predicting mouse size by weight), we use **multiple** variables (like weight and tail length) to make our prediction.

---

## Core Concept
Simple Linear Regression Equation:  
`Size = (Intercept) + (Slope × Weight)`

Multiple Regression Equation:  
`Size = (Intercept) + (Slope₁ × Weight) + (Slope₂ × Tail Length)`

### The Geometric Intuition
- In **Simple Linear Regression**, we are fitting a **Line** in a 2D space (X, Y).
- In **Multiple Regression** (with 2 variables), we are fitting a **Plane** in a 3D space (X, Y, Z).
- With 3+ variables, we fit a **Hyperplane** in a multi-dimensional space.

```mermaid
graph TD
    A[Dependent Variable: Size] 
    B[Independent Variable 1: Weight] -->|Slope 1| A
    C[Independent Variable 2: Tail Length] -->|Slope 2| A
    D[Independent Variable 3: Diet] -->|Slope 3| A
```

---

## Does It Give a Better Fit? (R-squared)

When we add variables to a model, the fit almost always gets better, or at worst, stays exactly the same. 

### Why?
Because the model can just set the new parameter's slope to `0` if it's useless. If it's even slightly useful, the model will use it.

- **R² (R-squared):** Measures the proportion of variance explained by the model.
- **Problem:** If you keep adding garbage variables (like what day of the week the mouse was born), R² will still go up. This makes R² a bad metric for comparing models with different numbers of parameters.

### The Solution: Adjusted R-squared
**Adjusted R²** scales the R² by the number of variables you used. 
- If you add a variable that doesn't improve the model significantly, Adjusted R² **goes down**.
- It penalizes you for adding useless variables!

---

## Which Variables Are Important? (P-values)

Multiple regression also provides a **p-value** for every single variable in the equation.
This helps us answer: *"Are we sure this variable is actually useful, or is it just random noise?"*

### Evaluating the Overall Model
We can also calculate an overall **F-statistic** and **p-value** for the *entire* multiple regression plane to see if it's significantly better than a flat plane (the mean).

---

## Can We Use Discrete Variables?

Yes! You can mix continuous variables (Weight) and discrete variables (Sex, Color) in Multiple Regression.

`Size = (Intercept) + (Slope₁ × Weight) + (Slope₂ × Sex)`
*(Where Sex might be coded as 0=Female, 1=Male)*

### Summary Diagram

```mermaid
pie title "What do you need for Multiple Regression?"
    "Continuous Variables" : 40
    "Discrete Variables" : 30
    "A mix of both!" : 30
```

---

## Key Takeaways
1. Multiple regression lets you use **multiple variables** to predict something.
2. The math is identical to simple linear regression, just with more dimensions.
3. Don't use normal R² to compare models, use **Adjusted R²**.
4. You can use **p-values** to find out which variables are doing the actual work!

---
*Bam!*
