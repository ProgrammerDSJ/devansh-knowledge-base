# Machine Learning Fundamentals: The Confusion Matrix

## Source Information
- **Title:** Machine Learning Fundamentals: The Confusion Matrix
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** a551666b-ccd2-4850-b92f-1d88678fd350

---

## Overview

The confusion matrix is a way to summarize how well a machine learning algorithm performed on test data.

---

## The Heart Disease Example (Binary Classification)

### The Data

**Clinical measurements:**
- Chest pain
- Good blood circulation
- Blocked arteries
- Weight

**Goal:** Predict whether someone will develop heart disease

**Machine Learning Methods Available:**
- Logistic regression
- K-nearest neighbors
- Random Forest
- Many others

### Process

1. **Divide data:** Split into training and testing sets (cross-validation can be used)
2. **Train:** Train all interested methods with training data
3. **Test:** Test each method on testing set
4. **Summarize:** Create confusion matrix for each method

---

## Understanding the Confusion Matrix

### Layout

```
                    KNOWN TRUTH
                    Has HD    No HD
PREDICTED   Has HD    TP        FP
            No HD     FN        TN
```

**Key Rule:**
- **Rows** = What the algorithm predicted
- **Columns** = The known truth

### Definitions

| Term | Definition | Location |
|------|------------|----------|
| **True Positives (TP)** | Patients with heart disease, correctly identified | Top-left |
| **True Negatives (TN)** | Patients without heart disease, correctly identified | Bottom-right |
| **False Negatives (FN)** | Patients with heart disease, incorrectly identified as not having it | Bottom-left |
| **False Positives (FP)** | Patients without heart disease, incorrectly identified as having it | Top-right |

### Interpreting the Numbers

**Random Forest Example:**
- TP = 142 (correctly identified patients with heart disease)
- TN = 110 (correctly identified patients without heart disease)
- FN = 29 (missed patients with heart disease)
- FP = 22 (falsely flagged patients without heart disease)

**Color Coding:**
- **Green boxes (diagonal):** Correct classifications
- **Red boxes (off-diagonal):** Misclassifications

---

## Comparing Methods

### Example Comparison: Random Forest vs K-Nearest Neighbors

**Random Forest:**
- Correct with heart disease: 142
- Correct without heart disease: 110

**K-Nearest Neighbors:**
- Correct with heart disease: 107
- Correct without heart disease: 79

**Conclusion:** Random Forest is better at both predictions → Choose Random Forest

### Example Comparison: Random Forest vs Logistic Regression

When confusion matrices are very similar, harder to choose.

**Solution:** Use more sophisticated metrics:
- Sensitivity
- Specificity
- ROC (Receiver Operating Characteristic)
- AUC (Area Under Curve)

---

## Multi-Class Confusion Matrix (3×3 Example)

### The Movie Preference Example

**Question:** Based on opinions about movies, can we predict someone's favorite movie?

**Three choices:**
- Troll 2
- Gore Police
- Cool as Ice

### 3×3 Matrix Layout

```
                    ACTUAL
                  Troll2  Gore  CoolIce
PREDICTED Troll2     TP    FP     FP
          Gore       FN    TP     FP
          CoolIce    FN    FN     TP
```

**Interpretation:**
- **Diagonal (green):** Algorithm predicted correctly
- **Off-diagonal (red):** Algorithm messed up

**Note:** In this example, the algorithm didn't perform very well (all three are terrible movies).

---

## General Pattern

### Matrix Size

| Number of Categories | Matrix Size |
|---------------------|-------------|
| 2 | 2×2 |
| 3 | 3×3 |
| 4 | 4×4 |
| n | n×n |

### Summary

**Confusion matrix tells you:**
- What the algorithm did **right** (diagonal)
- What the algorithm did **wrong** (off-diagonal)

---

## Key Takeaways

1. **Rows** = Predictions
2. **Columns** = Actual/Truth
3. **Diagonal** = Correct classifications
4. **Off-diagonal** = Errors
5. Compare methods by comparing their confusion matrices
6. For similar matrices, use additional metrics (sensitivity, specificity, ROC, AUC)

---

*Notes based on StatQuest video transcript*
