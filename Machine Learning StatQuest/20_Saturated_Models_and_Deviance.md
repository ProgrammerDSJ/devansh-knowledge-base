# Saturated Models and Deviance

## Source Information
- **Title:** Saturated Models and Deviance
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Deviance, Saturated Models, Log-Likelihood

---

## Overview

When looking at the output from a logistic regression in statistical software (like R or Python), you will often see metrics called **Null Deviance** and **Residual Deviance**. This video explains exactly what those numbers mean and how they measure the failure of your model.

---

## 1. What is a Saturated Model?

Before understanding Deviance, you have to understand a **Saturated Model**.

- Think of the **Null Model** as the *worst* possible model (a flat line).
- Think of the **Saturated Model** as the *best* possible model—a perfectly over-fit curve that runs exactly through every single data point.
- In a saturated model, the predicted probability is exactly `1` or `0` for every single data point, matching the actual data perfectly.

### The Log-Likelihood of a Saturated Model:
If the model perfectly predicts the data, the likelihood of every point is `1`.
`Log(1) = 0`!
So, the Total Log-Likelihood of a perfectly Saturated Model is **0**.

| Model Type | Description | Log-Likelihood |
|------------|-------------|----------------|
| Null Model | Worst (Flat average) | Very Negative Number |
| Proposed Model | Our nice S-curve | Less Negative Number |
| Saturated | Perfect (Connect-the-dots) | **0** |

---

## 2. Deviance

**Deviance** is simply a measure of how much your model *deviates* from the perfect, Saturated Model.

Since the Log-Likelihood of a Saturated model is 0, the math simplifies to:
`Deviance = 2 * [ LL(Saturated) - LL(Model) ]`
`Deviance = 2 * [ 0 - LL(Model) ]`
`Deviance = -2 * LL(Model)`

*(We multiply by 2 because it makes the deviance follow a Chi-Square distribution!)*

### Key Takeaway: Deviance is Bad!
- Deviance is basically the logistic equivalent of "Sum of Squared Errors" in linear regression.
- **Bigger Deviance** = Worse model (farther from being perfect).
- **Smaller Deviance** = Better model (closer to being perfect).

---

## 3. The Two Types of Deviance on Your Output

When you run a Logistic Regression, the summary gives you two deviance scores:

### 1. Null Deviance
- Represents how far off the **Null Model** is from the Saturated Model.
- Formula: `-2 * LL(Null Model)`
- It acts as the baseline (the worst-case scenario).

### 2. Residual Deviance
- Represents how far off **Your Proposed Model** is from the Saturated Model.
- Formula: `-2 * LL(Proposed Model)`
- It acts as your model's "error score."

```mermaid
graph TD
    A[Null Deviance: 84.5] --> B{Did it improve?}
    C[Residual Deviance: 32.2] --> B
    B -->|Yes! 32 is much smaller than 84!| D[Your Model Is Useful]
```

To calculate the p-value:
We take the difference (`Null Deviance - Residual Deviance`) and plug the result into a Chi-square distribution (with the proper degrees of freedom). 

---

## Summary
- A **Saturated Model** perfectly fits every dot and has a Log-Likelihood of 0.
- **Deviance** measures how much your model fails to be as good as the saturated model.
- `Deviance = -2 * Total Log-Likelihood`
- Statistical software uses the drop from **Null Deviance** to **Residual Deviance** to calculate how good your model really is!
