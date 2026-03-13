# ROC and AUC in R

## Source Information
- **Title:** ROC and AUC in R
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, pROC library, Machine Learning evaluation

---

## Overview

This video demonstrates how to generate ROC curves and calculate AUC in R using the `pROC` library using real data.

---

## 1. Required Libraries

The most popular library in R for plotting Receiver Operating Characteristic curves is `pROC`.

```R
# Install if necessary
# install.packages("pROC")

library(pROC)
```

---

## 2. Generating the Base Data

Before plotting an ROC curve, you need two things:
1. The **Actual Labels** (the Truth: e.g., 1 for diseased, 0 for healthy)
2. The **Predicted Probabilities** (from your logistic model, random forest, etc.)

```R
# Assuming you already fit a logistic regression model:
predicted_probs <- predict(logistic_model, type="response")

# And you have your original data column
actual_labels <- my_data$Heart_Disease
```

---

## 3. Plotting the ROC Curve

The `roc()` function from the `pROC` package generates the curve object, and plotting it is simple!

```R
# Construct the ROC object
# Note: First argument is truth, second is predictions
my_roc <- roc(actual_labels, predicted_probs)

# Plot it!
plot(my_roc, 
     main="ROC Curve for Heart Disease",
     col="blue", 
     lwd=3)
```

### Changing specific axes visuals:
By default, `pROC` plots `Specificity` on the X-axis (going backwards from 1 to 0). Sometimes you want it to look like standard textbook charts with `1-Specificity` (False Positive Rate) going from 0 to 1. 

```R
# Use legacy axes configuration
plot(my_roc, legacy.axes=TRUE)
```

---

## 4. Finding AUC and Confidence Intervals

Finding the Area Under the Curve is as simple as running the `auc()` function.

```R
auc(my_roc)
# Output: Area under the curve: 0.85
```

### Confidence Intervals for AUC
Is your AUC 0.85, or was that just a lucky sample? You can calculate 95% Confidence Intervals for the Area Under the Curve:

```R
ci.auc(my_roc)
# Output: 95% CI: 0.79-0.91 (DeLong)
```

---

## 5. Finding the Optimal Threshold

If you want R to tell you the mathematical "best" threshold (the point closest to the top-left corner), you can extract coordinates.

```R
plot(my_roc, 
     print.auc=TRUE,          # prints AUC directly on the graph!
     print.thres="best",      # prints the optimal threshold value!
     print.thres.best.method="youden") # The Youden index maximizes TPR and minimizes FPR
```

---

## Summary
- Using the `pROC` package in R makes ROC and AUC calculation incredibly fast.
- Provide the true values and predicted probabilities to the `roc()` function.
- `plot()` generates the curve.
- `auc()` generates the exact metric to compare models!
