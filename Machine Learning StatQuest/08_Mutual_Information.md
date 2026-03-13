# Mutual Information, Clearly Explained

## Source Information
- **Title:** Mutual Information, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** 3cf232cf-2366-4a92-a22c-0fbaf28493f6

---

## Overview

Mutual Information quantifies the relationship between two variables, similar to R² but applicable to both continuous and discrete data.

---

## The Problem

### Scenario

Have a dataset with many variables (features) and want to simplify data collection by removing redundant ones.

**Example:** Predict if someone loves the movie "Troll 2"

**Variables:**
- Likes popcorn (yes/no)
- Height (continuous)
- Other features

**Question:** Which variables are most useful for prediction?

### Why Not R²?

- R² only works with **continuous data**
- "Loves Troll 2" and "Likes Popcorn" are **discrete** (yes/no)
- **Solution:** Use **Mutual Information**

---

## What is Mutual Information?

**Like R²:**
- Numeric value indicating relationship strength

**Unlike R²:**
- Works with both continuous AND discrete variables
- No assumption of linear relationship

---

## The Equation

```
Mutual Information = Σ Σ P(X,Y) × log[P(X,Y) / (P(X) × P(Y))]
```

Where:
- **P(X,Y)** = Joint probability (probability of both X and Y occurring)
- **P(X), P(Y)** = Marginal probabilities (probability of just X or just Y)
- **Double summation** = Add over all combinations

---

## Understanding Probabilities

### Joint Probabilities

Probability of two things occurring together.

**Example:** Probability someone likes popcorn AND loves Troll 2
- 3 out of 5 people like popcorn and love Troll 2
- P(Likes Popcorn, Loves Troll 2) = 3/5 = 0.6

### Marginal Probabilities

Probability of just one thing occurring.

**Examples:**
- P(Doesn't like popcorn) = 2/5
- P(Doesn't love Troll 2) = 1/5

### Probability Table

```
                    LOVES TROLL 2
                    Yes      No      Marginal
LIKES POPCORN  Yes   3/5     0/5      3/5
               No    1/5     1/5      2/5

Marginal             4/5     1/5
```

**Key Properties:**
- Marginal probabilities are in the **margins** (hence the name)
- Can calculate marginals by summing rows/columns
- Example: P(Loves Troll 2) = 3/5 + 1/5 = 4/5

---

## Calculating Mutual Information: Example 1

### Original Data

- Mutual Information ≈ **0.22**

### Interpretation

- Value > 0 indicates some relationship
- Likes popcorn provides some information about Loves Troll 2

---

## Scenario 2: One Variable Never Changes

### Change

Set "Likes Popcorn" to always YES.

### Result

Mutual Information = **0**

### Why?

- If a variable never changes, it can't tell us anything about other variables
- No variation = no information = zero mutual information

---

## Scenario 3: Variables Change in Same Way

### Change

- Likes Popcorn = YES when Loves Troll 2 = YES
- Likes Popcorn = NO when Loves Troll 2 = NO

### Result

Mutual Information ≈ **0.5**

### Why Higher?

- Both variables change
- Changes are related (synchronized)
- More information shared between variables
- Value (0.5) > original (0.22)

---

## Scenario 4: Variables Change in Opposite Ways

### Change

- Likes Popcorn = YES when Loves Troll 2 = NO
- Likes Popcorn = NO when Loves Troll 2 = YES

### Result

Mutual Information ≈ **0.5**

### Key Insight

- Same mutual information as Scenario 3
- Direction doesn't matter
- What matters: Changes in one tell us exactly what's happening in the other

---

## Pattern Summary

| Scenario | Mutual Information | Interpretation |
|----------|-------------------|----------------|
| Original data | 0.22 | Some relationship |
| One variable never changes | 0 | No information |
| Variables change together (same direction) | ~0.5 | Strong relationship |
| Variables change together (opposite direction) | ~0.5 | Strong relationship |

---

## Mutual Information with Continuous Variables

### Handling Continuous Data (like Height)

**Method:**
1. Create a **histogram** of continuous values
2. Use each bin as a **discrete category**
3. Calculate joint and marginal probabilities using bins

**Example:**
- Histogram with 3 bins for height
- Table has 3 columns (one per bin)
- 6 terms in expanded equation (3 bins × 2 Troll 2 outcomes)

**Result:** Can calculate mutual information between continuous and discrete variables.

---

## Technical Note: Log of Zero

**Problem:**
- log(0) is undefined
- But what if P(X,Y) = 0?

**Solution:**
- As x approaches 0: x × log(x) → 0
- Terms with zero probability simply equal zero

---

## Relationship to Entropy

### Connection

Mutual Information can be derived from **entropy** and shares similar equation structure:

```
Entropy = -Σ P(x) × log(P(x))
Mutual Information = Σ Σ P(X,Y) × log[P(X,Y) / (P(X) × P(Y))]
```

### Interpretation

- Entropy = expected surprise
- Mutual Information = how much surprise in one variable relates to surprise in another

**Examples:**
- One variable never changes → Entropy = 0 → Mutual Information = 0
- Both variables have high entropy and are related → High mutual information

---

## Summary

| Aspect | Description |
|--------|-------------|
| **What it measures** | Relationship between two variables |
| **Range** | 0 to ∞ (higher = stronger relationship) |
| **Works with** | Both discrete and continuous variables |
| **Zero means** | No relationship (one variable is constant) |
| **Higher values mean** | Changes in one variable tell us about changes in the other |
| **Related to** | Entropy (can be derived from it) |

**Use Case:** Feature selection - identify which variables are most informative for prediction.

---

*Notes based on StatQuest video transcript*
