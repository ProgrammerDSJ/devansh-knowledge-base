# Linear Regression, Clearly Explained

## Source Information
- **Title:** Linear Regression, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** d4519605-4983-4352-af4d-e33c3609bbf9

---

## Overview

Linear regression (also called General Linear Models) is a powerful statistical method with three main components:
1. Fitting a line using least squares
2. Calculating R²
3. Calculating a p-value for R²

---

## Part 1: Fitting a Line Using Least Squares

### The Data Example

- **Dataset:** Mice measurements
- **Variables:** Mouse weight (X) and mouse size (Y)
- **Goal:** Use weight to predict size

### The Process

**Step 1: Draw a line through the data**

**Step 2: Measure distances from line to data points**
- Distance = residual
- Squared to ensure positive values

**Step 3: Find the best fit**
- Rotate the line
- For each rotation:
  - Measure residuals (distance from line to data)
  - Square each residual
  - Sum the squares
- Find the rotation with the **least sum of squares**

**Why "Least Squares"?**
- Minimizes the sum of squared residuals
- Squaring prevents negative distances from canceling positive ones

---

## Part 2: Calculating R² (R-squared)

### What R² Tells Us

R² indicates **how much of the variation in Y can be explained by X**.

### The Process

**Step 1: Calculate variation around the mean**
- Draw horizontal line at average Y value
- Measure distance from mean to each data point
- Square and sum: **SS_mean** (sum of squares around mean)
- Variance around mean = SS_mean / n

**Step 2: Calculate variation around the fitted line**
- Measure distance from fitted line to each data point
- Square and sum: **SS_fit** (sum of squares around fit)
- Variance around fit = SS_fit / n

**Step 3: Calculate R²**

```
R² = (Variation around mean - Variation around fit) / Variation around mean

Or equivalently:
R² = (SS_mean - SS_fit) / SS_mean
```

### Interpreting R²

| Scenario | SS_mean | SS_fit | R² | Interpretation |
|----------|---------|--------|-----|----------------|
| Perfect fit | 11.1 | 0 | 1.0 (100%) | X explains 100% of Y variation |
| Partial fit | 11.1 | 4.4 | 0.6 (60%) | X explains 60% of Y variation |
| No fit | 11.1 | 11.1 | 0 (0%) | X explains 0% of Y variation |

**Key Points:**
- R² = 1.0 (100%): Perfect prediction
- R² = 0.6 (60%): 60% reduction in variance when X is considered
- R² = 0: X provides no explanatory power

---

## Part 3: Calculating P-value for R²

### Why We Need a P-value

R² tells us how well the model fits, but:
- With only 2 data points, R² = 100% (can always draw a line through 2 points)
- This doesn't mean anything statistically
- We need to determine if R² is **statistically significant**

### The F-statistic

```
F = (Variation explained by the model) / (Variation not explained by the model)

F = (Variance around mean - Variance around fit) / Variance around fit

Or using sums of squares:
F = [(SS_mean - SS_fit)/(p_mean - p_fit)] / [SS_fit/(n - p_fit)]
```

Where:
- p_mean = number of parameters in mean line (always 1)
- p_fit = number of parameters in fitted line
- n = sample size

**Degrees of Freedom:**
- Numerator: p_fit - p_mean (extra parameters in fit)
- Denominator: n - p_fit (residual degrees of freedom)

### Interpreting F

- **Large F:** Model explains lots of variation (good)
- **Small F:** Model explains little variation (bad)

### From F to P-value

1. Generate many random datasets
2. Calculate F for each
3. Create histogram of F values
4. Compare your F to the distribution
5. P-value = (Number of random F values ≥ your F) / (Total number of randomizations)

**In Practice:**
- Use standard F-distribution curves
- Shape determined by degrees of freedom
- Larger sample size → Distribution tapers faster → Smaller p-values possible

---

## Multiple Regression (Example)

### Scenario
- Predicting: Body length (Y)
- Predictors: Weight and tail length (X₁, X₂)

### Equation
```
Body length = intercept + (0.7 × weight) + (0.5 × tail length)
```

### Visualizing
- Requires 3D graph
- Fits a **plane** instead of a line
- Least squares estimates 3 parameters

### Adjusted R²

**Problem:** More parameters always improve or maintain SS_fit (never make it worse).

**Example:**
```
Size = 0.3 + weight + coin_flip + favorite_color + astrological_sign + ...
```

- Random parameters might accidentally reduce SS_fit
- **Solution:** Use **adjusted R²** that accounts for number of parameters

---

## Summary

| Concept | What It Measures | Goal |
|---------|------------------|------|
| Least Squares | Best fitting line | Minimize sum of squared residuals |
| R² | Proportion of variance explained | Higher is better |
| P-value | Statistical significance of R² | Smaller is better |
| F-statistic | Ratio of explained to unexplained variance | Higher is better |

**Key Requirement:**
- Need **both** large R² AND small p-value for an interesting result

---

*Notes based on StatQuest video transcript*
