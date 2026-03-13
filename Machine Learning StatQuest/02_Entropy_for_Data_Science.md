# Entropy (for data science) Clearly Explained

## Source Information
- **Title:** Entropy (for data science) Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** abf9f9eb-738c-40f7-94d0-83f9db68a40d

---

## Overview

Entropy is a fundamental concept in data science used for:
- Building classification trees
- Calculating Mutual Information
- Relative entropy (Kullback-Leibler distance)
- Cross-entropy (used in t-SNE, UMAP)

All these applications use entropy to **quantify similarities and differences**.

---

## Prerequisites

This video assumes familiarity with **expected values**.

---

## Understanding Surprise

Before understanding entropy, we must understand **surprise**.

### The Chicken Example

Three areas (A, B, C) contain orange and blue chickens:

**Area A:** 6 orange, 1 blue
- Higher probability of picking orange
- Picking orange: Not surprising
- Picking blue: Relatively surprising

**Area B:** 1 orange, 10 blue
- Higher probability of picking blue
- Picking blue: Not surprising
- Picking orange: Relatively surprising

**Area C:** Equal number of orange and blue
- Equal probability for either
- Equal surprise regardless of choice

### Key Insight

**Surprise is inversely related to probability:**
- Low probability → High surprise
- High probability → Low surprise

---

## Calculating Surprise

### Why Not Just Use Inverse Probability?

**Problem:** Using simple inverse (1/p) doesn't work perfectly.

**Example:** A coin that always lands on heads
- Probability of heads = 1
- Should have zero surprise (always get heads)
- But inverse probability = 1/1 = 1 (not zero)

### The Solution: Log of Inverse Probability

**Formula:**
```
Surprise = log₂(1/p) = -log₂(p)
```

**Why log base 2?**
- When calculating surprise for two outcomes (e.g., heads/tails)
- It's customary to use log base 2

**Properties:**
- When p = 1: log₂(1) = 0 (no surprise)
- When p = 0: log₂(0) is undefined (something impossible has undefined surprise)

---

## Calculating Total Surprise

### Example: Coin Toss

Coin with:
- 90% heads
- 10% tails

**Surprise for heads:** log₂(1/0.9) = log₂(1.11) ≈ 0.15

**Surprise for tails:** log₂(1/0.1) = log₂(10) = 3.32

**Sequence: Heads, Heads, Tails**

Probability = 0.9 × 0.9 × 0.1 = 0.081

Total Surprise = Surprise(Heads) + Surprise(Heads) + Surprise(Tails)
               = 0.15 + 0.15 + 3.32
               = 3.62

Or calculated directly: log₂(1/0.081) ≈ 3.62

**Key Property:** Total surprise for a sequence = sum of individual surprises

---

## Calculating Entropy

### From Surprise to Entropy

Entropy is the **expected surprise** or **average surprise per event**.

**Process:**
1. Calculate expected number of times each outcome occurs in N trials
   - Heads: 0.9 × 100 = 90 times
   - Tails: 0.1 × 100 = 10 times

2. Calculate total expected surprise
   - 90 × 0.15 = 13.5 (from heads)
   - 10 × 3.32 = 33.2 (from tails)
   - Total = 46.7

3. Divide by number of trials
   - Entropy = 46.7 / 100 = **0.47**

**Interpretation:** On average, we expect 0.47 surprise per coin flip.

---

## Entropy Formula

### Basic Formula

```
Entropy = Σ [p(x) × Surprise(x)]
        = Σ [p(x) × log₂(1/p(x))]
```

Where:
- p(x) = probability of outcome x
- Sum is over all possible outcomes

### Standard Formula (Claude Shannon, 1948)

```
Entropy = -Σ [p(x) × log₂(p(x))]
```

This is algebraically equivalent but is the standard form seen in literature.

---

## Entropy Examples (Chicken Areas)

### Area A: 6 orange, 1 blue (Total: 7)

**Probabilities:**
- Orange: 6/7
- Blue: 1/7

**Calculation:**
```
Entropy = (6/7) × log₂(7/6) + (1/7) × log₂(7/1)
        ≈ 0.59
```

**Interpretation:** Entropy is closer to orange surprise because picking orange is more likely.

### Area B: 1 orange, 10 blue (Total: 11)

**Probabilities:**
- Orange: 1/11
- Blue: 10/11

**Calculation:**
```
Entropy = (1/11) × log₂(11/1) + (10/11) × log₂(11/10)
        ≈ 0.44
```

**Interpretation:** Entropy is closer to blue surprise. Also, entropy is lower than Area A because there's more certainty (higher probability of blue).

### Area C: Equal numbers

**Entropy = 1.0**

This is the highest entropy because there's maximum uncertainty - equal probability for both outcomes.

---

## What Entropy Tells Us

**Entropy quantifies the similarity or difference in the number of types:**

- **Highest entropy:** Equal number of both types (Area C)
- **Lower entropy:** Difference in number of types increases (Areas A and B)
- **Entropy decreases:** As difference between types increases

**Key Insight:**
- More uniform distribution → Higher entropy
- More skewed distribution → Lower entropy

---

## Summary

1. **Surprise** is inversely related to probability
2. **Surprise** = log₂(1/p) = -log₂(p)
3. **Entropy** is the expected (average) surprise
4. Entropy is highest when outcomes are equally likely
5. Entropy decreases when one outcome becomes more likely
6. Entropy is used throughout data science for quantifying differences

---

*Notes based on StatQuest video transcript*
