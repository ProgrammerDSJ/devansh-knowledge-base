# ROC and AUC, Clearly Explained!

## Source Information
- **Title:** ROC and AUC, Clearly Explained!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification Metrics, Thresholds, True Positive Rate

---

## Overview

When building classification models (like Logistic Regression or Random Forests), predicting probabilities isn't the final step. We must choose a **Threshold** (cutoff) to make the final Yes/No decision. **ROC** helps us decide which threshold is best, and **AUC** helps us decide which ML model is best!

---

## 1. The Threshold Problem

Imagine Logistic regression outputs a probability (e.g., 0.45) that a patient has heart disease.
- If we set the cutoff at **0.5**, this patient is classified as "Healthy" (Negative).
- If we set the cutoff at **0.4**, this patient is classified as "Diseased" (Positive).

Which cutoff should we use? 
Every time you move the threshold, you change the number of **True Positives**, **False Positives**, **True Negatives**, and **False Negatives** (the Confusion Matrix).

---

## 2. Deriving the ROC Curve

The **Receiver Operating Characteristic (ROC)** curve helps us visualize the trade-offs of every possible threshold at the exact same time!

### The Two Axes of ROC:
1. **Y-axis:** True Positive Rate (Sensitivity)
   - `TPR = True Positives / Total Actual Positives`
   - Goal: Maximize this! Find all the sick people!
2. **X-axis:** False Positive Rate (1 - Specificity)
   - `FPR = False Positives / Total Actual Negatives`
   - Goal: Minimize this! Don't falsely diagnose healthy people!

### How we plot the line:
1. Start with a threshold of **1.0** (Probability > 100% to be classified positive... so everyone is negative). 
   - TPR = 0, FPR = 0
2. Slowly lower the threshold (e.g., to 0.9, then 0.8, then 0.7...)
3. Every time a new person gets classified as Positive, plot a new dot on the graph based on the new TPR and FPR.
4. If you reach a threshold of **0.0** (Probability > 0%, everyone is positive!)
   - TPR = 1, FPR = 1

Connect the dots, and you get the ROC Curve!

```mermaid
graph TD
    A[Threshold = 1.0] --> B(0% FPR, 0% TPR)
    B --> C(Lower Threshold)
    C --> D(More True Positives, But Also More False Positives)
    D --> E[Threshold = 0.0]
    E --> F(100% FPR, 100% TPR)
```

---

## 3. How to Pick a Threshold using ROC

Once the ROC curve is drawn, you can find the perfect threshold for your specific real-world problem.

- If **False Positives are expensive/dangerous** (e.g., sending someone to jail based on faulty evidence): Pick a point on the far Left (Low FPR, even if it means missing true positives).
- If **False Negatives are dangerous** (e.g., diagnosing a fatal but treatable disease): Pick a point higher up (High TPR), accepting that you will get more false positives.

A good general rule of thumb is finding the dot closest to the **top-left corner**!

---

## 4. AUC (Area Under the Curve)

While ROC helps us pick a threshold, **AUC** helps us answer: "Which machine learning algorithm performed best?"

### Comparing ML Models
If we have a Random Forest model and a Logistic Regression Model:
1. Draw the ROC curve for both models on the same graph.
2. Calculate the total **Area Under the Curve (AUC)** for each.

- **AUC = 1.0:** Perfect model. Identifies 100% true positives with 0 false positives.
- **AUC = 0.5 (A diagonal line):** Terrible model. It's exactly the same as flipping a coin.

**Rule:** The model with the higher AUC is the superior classifier!

---

## Summary
- **ROC (Receiver Operating Characteristic):** A line graph to visualize the trade-off between True Positives and False Positives across ALL probability thresholds.
- Used to help pick the perfect threshold.
- **AUC (Area Under the Curve):** The numeric area beneath the ROC line.
- Used to compare entirely different Machine Learning models against each other!
