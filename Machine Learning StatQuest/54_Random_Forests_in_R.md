# StatQuest: Random Forests in R

## Source Information
- **Title:** StatQuest: Random Forests in R
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** R Programming, randomForest library

---

## Overview

Implementing Random Forests in R is a one-liner thanks to the `randomForest` package. This library natively supports calculating Out-Of-Bag error, proximity matrices, and feature importance all simultaneously!

---

## 1. Preparing the Data

There is no complex scaling or dummy-variable encoding required for Random Forests.
The only requirement is that you use `as.factor()` to explicitly tell R which categorical columns are text strings vs numeric rankings.

```R
library(randomForest)

# Tell R the output is categorical
my_data$Heart_Disease <- as.factor(my_data$Heart_Disease)

# Fix missing data immediately if required
# (Note: Use rfImpute() to leverage the powerful Proximity-Matrix imputation learned in Part 2!)
my_data_imputed <- rfImpute(Heart_Disease ~ ., data=my_data, iter=6)
```

---

## 2. Building the Forest

Fitting the model requires exactly one line of code!

```R
# Fit the Random Forest
# proximity=TRUE forces it to calculate the matrix so we can draw MDS plots later!
rf_model <- randomForest(Heart_Disease ~ ., 
                         data=my_data_imputed, 
                         proximity=TRUE)

# Display the OOB Error Matrix automatically!
print(rf_model)
```

**The Output Matrix:**
When you print the model, you don't even have to write testing code. R automatically provides the Confusion Matrix based exclusively on the Untouched (OOB) data. You will see exactly how many Positives and Negatives the Forest correctly predicted!

---

## 3. Optimizing the number of Variables (mtry)

By default, classification forests randomly allow the square root of the total variables (`sqrt(N)`) to be viewed at each node split. Is this the best number? Sometimes `sqrt(N) + 1` produces better accuracy. Let's find out!

```R
# Create arrays to store the output Error Rates
oob_error_rates <- vector("numeric", 10)

# Iterate through 1 to 10 allowed variables
for(i in 1:10) {
  temp_model <- randomForest(Heart_Disease ~ ., data=my_data_imputed, mtry=i, ntree=500)
  
  # Extract the final OOB error from the model log
  oob_error_rates[i] <- temp_model$err.rate[500, "OOB"]
}

# Find the specific 'mtry' number that gave the lowest error!
best_mtry <- which.min(oob_error_rates)
```

---

## 4. Visualizing the Data (MDS Scaling)

Because we told the model to calculate `proximity=TRUE`, we can instantly generate a breathtaking 2D map of our complex multi-dimensional tree boundaries!

```R
# Extract the Proximity Matrix and convert to Distance Matrix (1 - Proximity)
distance_matrix <- as.dist(1 - rf_model$proximity)

# Run Classical MDS
mds_result <- cmdscale(distance_matrix, eig=TRUE, k=2)

# Calculate Scree Percentages
mds_var <- round(mds_result$eig / sum(mds_result$eig) * 100, 1)

# Plot it using ggplot2! (Skipping the formatting code for brevity)
```

If the Random Forest thinks two people are extraordinarily similar, they will be plotted directly next to each other on the resulting 2D graph!

---

## Summary
- Fix missing data using `rfImpute()`.
- Run the algorithm using `randomForest(formula, data, proximity=TRUE)`.
- Extract the Confusion Matrix and OOB Error natively from the model object.
- Easily map the invisible, high-dimensional boundaries of the Forest into a 2D `ggplot2` graphic using Multi-Dimensional Scaling!
