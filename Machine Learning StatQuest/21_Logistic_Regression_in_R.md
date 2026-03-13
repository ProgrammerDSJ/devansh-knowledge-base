# Logistic Regression in R, Clearly Explained!!!!

## Source Information
- **Title:** Logistic Regression in R, Clearly Explained!!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, `glm()` function, Implementation

---

## Overview

This video walks through performing Logistic Regression using the statistical programming language R.

---

## 1. Preparing the Data

Before running a Logistic Regression, you need to make sure your categorical variables (like True/False, Male/Female) are properly formatted as **factors** in R.

```R
# Check structure to ensure categorical variables are factors
str(my_data)

# Convert if necessary
my_data$Gender <- as.factor(my_data$Gender)
```

**Dealing with Missing Data:**
Logistic Regression in R drops missing values by default. If your data has a lot of `NA`s, you might need to handle imputation first or be aware of the rows being dropped.

---

## 2. Fitting the Model `glm()`

In R, Linear Regression uses `lm()`.  
Logistic Regression uses `glm()` (Generalized Linear Models), and you *must specify* the `family` as `binomial` (since we are flipping a coin: 0 or 1).

```R
# Fit the model
logistic_model <- glm(Heart_Disease ~ ., 
                      data=my_data, 
                      family="binomial")

# View the results
summary(logistic_model)
```

---

## 3. Interpreting the Summary Output

The `summary()` function is the most important output. It provides:

1. **Call:** The formula you typed in.
2. **Deviance Residuals:** A summary of how individual points deviate from the model. (Symmetrical values centered around 0 are good).
3. **Coefficients:** 
   - **Estimate:** The Log(Odds) coefficients!
   - **Std. Error:** The standard error of the log(odds).
   - **z value:** The Z-score (Estimate / Std.Error).
   - **Pr(>|z|):** The p-value for each specific variable! (If this is < 0.05, that specific variable is significant).

```mermaid
graph TD
    A[Variable: Weight] --> B(Log-Odds Estimate: 0.15)
    A --> C(p-value: 0.002)
    C -->|Less than 0.05!| D[Weight is a statistically significant predictor!]
```

---

## 4. Overall Model Performance

At the bottom of the summary, R spits out:
- **Null deviance:** Deviance for the Intercept-only model.
- **Residual deviance:** Deviance for your proposed model.
- **AIC:** Akaike Information Criterion (useful for comparing different models; lower is better, penalizes complex models).

### Calculating the Overall p-value
To see if your model is statistically significant as a whole, you need to calculate the difference in deviance and test it against a Chi-Square distribution.

```R
# Difference in deviance
chi_val <- logistic_model$null.deviance - logistic_model$deviance

# Difference in Degrees of Freedom
df_diff <- logistic_model$df.null - logistic_model$df.residual

# Calculate p-value
p_value <- 1 - pchisq(chi_val, df_diff)
```

If the p-value is tiny (e.g., < 0.05), your Logistic Regression provides a statistically significant fit to the data!
