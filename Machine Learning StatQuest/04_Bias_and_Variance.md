# Machine Learning Fundamentals: Bias and Variance

## Source Information
- **Title:** Machine Learning Fundamentals: Bias and Variance
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** b6b23a3c-64da-4076-8f6e-8608ede77706

---

## Overview

This video explains the fundamental machine learning concepts of **bias** and **variance**, and how they relate to overfitting.

---

## The Example Scenario

### Data
- Measurements of mouse weight and height
- Pattern: Light mice tend to be short, heavier mice tend to be taller
- After a certain weight, mice don't get taller, just more obese (curved relationship)

### Goal
Predict mouse height given its weight.

### Data Split
- **Training set** (blue dots): Used to train algorithms
- **Testing set** (green dots): Used to evaluate algorithms

---

## Method 1: Linear Regression (Straight Line)

### Characteristics
- Fits a **straight line** to the training data
- The line lacks flexibility to replicate curves
- **Cannot** accurately capture the arc in the true relationship

### Bias
- The straight line **cannot curve** like the true relationship
- This inability is called **bias**
- Linear regression has **relatively large bias**

### Performance on Training Data
- Sum of squared residuals > 0
- Line doesn't fit training data perfectly

### Performance on Testing Data
- Sum of squared residuals: Lower than squiggly line
- More consistent performance across different datasets

### Variance
- Straight line has **low variance**
- Sums of squares are similar for different datasets
- Predictions are consistently "good" (not great, but consistent)

---

## Method 2: Flexible Model (Squiggly Line)

### Characteristics
- Fits a **super flexible squiggly line** to the training set
- Can hug the training data along the arc
- Matches the true relationship closely on training data

### Bias
- Squiggly line can handle the curve
- Has **very little bias**

### Performance on Training Data
- Fits data extremely well
- Sum of squared residuals = 0 (perfect fit)
- **Wins** the contest for training data fit

### Performance on Testing Data
- **Terrible job** fitting testing data
- Sum of squared residuals: High
- **Loses** the contest for testing data fit

### Variance
- Squiggly line has **high variance**
- Results in vastly different sums of squares for different datasets
- Hard to predict performance on future data
- Sometimes good, sometimes terrible

---

## Key Definitions

### Bias
- Inability of a machine learning method to capture the true relationship
- High bias = model too simple (underfitting)
- Low bias = model can capture true patterns

### Variance
- Difference in fits between different datasets
- High variance = inconsistent performance
- Low variance = consistent performance

### Overfitting
- When a model fits training data really well but testing data poorly
- The squiggly line is **overfit** to the training data

---

## The Bias-Variance Tradeoff

### The Ideal Algorithm
Should have:
1. **Low bias:** Accurately model the true relationship
2. **Low variance:** Consistent predictions across different datasets

### The Tradeoff
- Simple models (straight line): High bias, low variance
- Complex models (squiggly line): Low bias, high variance

### Finding the Sweet Spot
Need to find balance between:
- **Simple models:** May underfit (high bias)
- **Complex models:** May overfit (high variance)

---

## Methods to Find the Sweet Spot

Three common techniques:

1. **Regularization**
2. **Boosting**
3. **Bagging** (example: Random Forest)

---

## Summary Table

| Model | Bias | Variance | Training Fit | Testing Fit |
|-------|------|----------|--------------|-------------|
| Straight Line (Linear Regression) | High | Low | Okay | Good (consistent) |
| Squiggly Line (Flexible Model) | Low | High | Perfect | Poor (overfit) |

**Key Takeaway:** The ideal algorithm has both low bias and low variance, finding the sweet spot between too simple and too complex.

---

*Notes based on StatQuest video transcript*
