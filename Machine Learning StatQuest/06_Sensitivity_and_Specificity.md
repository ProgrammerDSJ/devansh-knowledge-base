# Machine Learning Fundamentals: Sensitivity and Specificity

## Source Information
- **Title:** Machine Learning Fundamentals: Sensitivity and Specificity
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** d80ba55f-b238-4e66-9294-57ec2480c4d1

---

## Overview

This video explains how to calculate and interpret **sensitivity** and **specificity** using confusion matrices.

---

## Prerequisites

Assumes familiarity with the **confusion matrix**.

---

## Part 1: Binary Classification (2×2 Confusion Matrix)

### The Heart Disease Example

**Two categories:**
- Has heart disease
- Does not have heart disease

### Confusion Matrix Layout

```
                    KNOWN TRUTH
                    Has HD    No HD
PREDICTED   Has HD    TP        FP
            No HD     FN        TN
```

**Where:**
- **True Positives (TP):** Patients with heart disease, predicted to have heart disease
- **True Negatives (TN):** Patients without heart disease, predicted not to have heart disease
- **False Negatives (FN):** Patients with heart disease, predicted not to have it
- **False Positives (FP):** Patients without heart disease, predicted to have it

### Calculating Sensitivity

**Definition:** Percentage of patients **with heart disease** correctly identified

**Formula:**
```
Sensitivity = TP / (TP + FN)
```

**Example Calculation (Logistic Regression):**
- TP = 139
- FN = 32
- Sensitivity = 139 / (139 + 32) = 139 / 171 = **0.81 (81%)**

**Interpretation:** 81% of people with heart disease were correctly identified.

### Calculating Specificity

**Definition:** Percentage of patients **without heart disease** correctly identified

**Formula:**
```
Specificity = TN / (TN + FP)
```

**Example Calculation (Logistic Regression):**
- TN = 112
- FP = 20
- Specificity = 112 / (112 + 20) = 112 / 132 = **0.85 (85%)**

**Interpretation:** 85% of people without heart disease were correctly identified.

### Comparison Example: Random Forest vs Logistic Regression

**Random Forest Results:**
- Sensitivity: 0.83 (83%)
- Specificity: 0.83 (83%)

**Logistic Regression Results:**
- Sensitivity: 0.81 (81%)
- Specificity: 0.85 (85%)

**Comparison:**
- Random Forest: Better at identifying patients **with** heart disease (higher sensitivity)
- Logistic Regression: Better at identifying patients **without** heart disease (higher specificity)

**Decision Criteria:**
- Choose **Logistic Regression** if correctly identifying patients **without** heart disease is more important
- Choose **Random Forest** if correctly identifying patients **with** heart disease is more important

---

## Part 2: Multi-Class Classification (3×3 Confusion Matrix)

### The Movie Preference Example

**Three categories:**
- Troll 2
- Gore Police
- Cool as Ice

### Key Difference

With multiple categories:
- No single sensitivity/specificity value for entire matrix
- Calculate **separate sensitivity and specificity for each category**

### Calculating for "Troll 2"

**Confusion Matrix:**
```
                  ACTUAL
                Troll2  Gore  CoolIce
PREDICTED Troll2   12    112    83
          Gore     102    23    92
          CoolIce   93    77    17
```

**Sensitivity for Troll 2:**
```
TP = 12 (correctly predicted Troll 2)
FN = 112 + 83 = 195 (loved Troll 2 but predicted other movies)
Sensitivity = 12 / (12 + 195) = 12 / 207 = **0.06 (6%)**
```

**Interpretation:** Only 6% of people who loved Troll 2 were correctly identified.

**Specificity for Troll 2:**
```
TN = 23 + 77 + 92 + 17 = 209 (correctly predicted other movies)
FP = 102 + 93 = 195 (loved other movies but predicted Troll 2)
Specificity = 209 / (209 + 195) = 209 / 404 = **0.52 (52%)**
```

**Interpretation:** 52% of people who loved Gore Police or Cool as Ice were correctly identified.

### Calculating for "Gore Police"

**Sensitivity:**
```
TP = 23
FN = 102 + 92 = 194
Sensitivity = 23 / (23 + 194) = **0.11 (11%)**
```

**Specificity:**
```
TN = 12 + 93 + 83 + 17 = 205
FP = 112 + 77 = 189
Specificity = 205 / (205 + 189) = **0.52 (52%)**
```

### Pattern

- For 3 categories: Calculate sensitivity and specificity 3 times (once per category)
- For 4 categories: Calculate sensitivity and specificity 4 times
- And so on...

---

## Summary

### Formulas

| Metric | Formula | What It Measures |
|--------|---------|------------------|
| **Sensitivity** | TP / (TP + FN) | % of actual positives correctly identified |
| **Specificity** | TN / (TN + FP) | % of actual negatives correctly identified |

### When to Use Each

| Goal | Priority |
|------|----------|
| Correctly identifying positives is most important | Choose method with **higher sensitivity** |
| Correctly identifying negatives is most important | Choose method with **higher specificity** |

### Multi-Class Considerations

- Each category needs its own sensitivity and specificity
- No single summary statistic for entire confusion matrix
- Compare methods category by category

---

*Notes based on StatQuest video transcript*
