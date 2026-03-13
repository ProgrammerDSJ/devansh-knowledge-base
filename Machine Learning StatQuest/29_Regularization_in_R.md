# Ridge, Lasso and Elastic-Net Regression in R

## Source Information
- **Title:** Ridge, Lasso and Elastic-Net Regression in R
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, glmnet package, Regularization implementation

---

## Overview

Implementing Ridge, Lasso, and Elastic-Net in R requires the extremely popular `glmnet` library. This library is hyper-optimized for matrices, so it uses slightly different formatting than the standard `lm()` or `glm()`.

---

## 1. Preparing the Data

Because `glmnet` uses fast Linear Algebra under the hood, it doesn't take standard R Syntax like `y ~ .`. It requires a literal **Matrix** for X, and a **Vector** for y.

```R
library(glmnet)

# Convert independent variables to a matrix format
x <- data.matrix(my_data[, -1]) # assuming Y is the first column

# Establish Y as a standalone vector
y <- my_data$Heart_Disease
```

---

## 2. Choosing the Alpha (The Penalty Type)

`glmnet` controls the penalty type using a parameter called `alpha`.

| Alpha value | Algorithm | Formula Used |
|-------------|-----------|--------------|
| `alpha = 0` | Ridge Regression | 100% L2 Penalty |
| `alpha = 1` | Lasso Regression | 100% L1 Penalty |
| `0 < alpha < 1` | Elastic-Net | Mix of both penalties! |

---

## 3. Finding Lambda using Cross Validation

`glmnet` handles the complex process of doing 10-fold cross validation to dial in the perfect Lambda for you via the `cv.glmnet` function!

```R
# Find optimal Lambda for Ridge
cv_ridge <- cv.glmnet(x, y, alpha = 0)

# Plotting it shows a U-shaped curve where the error drops and then rises again!
plot(cv_ridge)

# Extract the literal Best Lambda value!
best_lambda_ridge <- cv_ridge$lambda.min
```

---

## 4. Fitting the Final Model

Once we know the best Lambda, we fit the final model using `glmnet()`.

```R
# Fit Ridge Regression using the Lambda we discovered
final_ridge <- glmnet(x, y, alpha = 0, lambda = best_lambda_ridge)

# View coefficients
coef(final_ridge)
```

If you do the process identically but change `alpha = 1`, you will run **Lasso**. 
When you view the coefficients for the Lasso model, you will explicitly see `.` where numbers used to be. A `.` in the `glmnet` summary completely means the parameter slope was squashed to **Exactly 0** and removed from the model!

---

## Summary
- Use `data.matrix()` to prepare data for `glmnet`.
- `alpha = 0` is Ridge. `alpha = 1` is Lasso.
- Always use `cv.glmnet()` to let R magically determine the perfect `lambda` penalty multiplier!
- Extract the `lambda.min` and feed it into `glmnet()` for your final model.
