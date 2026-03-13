# The Sensitivity, Specificity, Precision, Recall Sing-a-Long

## Source Information
- **Title:** The Sensitivity, Specificity, Precision, Recall Sing-a-Long!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** c25e2b52-c5fb-4939-98f8-be62952e77a5

---

## Overview

This video is a musical summary of key machine learning metrics in the form of a song.

---

## The Song Lyrics / Key Definitions

### Sensitivity
> "Sensitivity is the percentage of actual positives correctly predicted"

**Formula:**
```
Sensitivity = True Positives / (True Positives + False Negatives)
```

**Meaning:**
- Of all the people who actually have the condition
- What percentage did we correctly identify?
- Also called: **Recall** ("recall hits us back to the start")

---

### Specificity
> "Specificity is the percentage of actual negatives correctly predicted"

**Formula:**
```
Specificity = True Negatives / (True Negatives + False Positives)
```

**Meaning:**
- Of all the people who don't have the condition
- What percentage did we correctly identify as negative?

---

### Precision
> "Precision is something different, it's the percentage of predicted positives correctly predicted"

**Formula:**
```
Precision = True Positives / (True Positives + False Positives)
```

**Meaning:**
- Of all the people we predicted as positive
- What percentage actually are positive?

**Key Point:** Different from sensitivity/specificity - looks at predictions, not actuals

---

### Recall
> "Recall hits us back to the start, is the same as sensitivity"

**Key Point:**
- **Recall = Sensitivity**
- Two names for the same metric

---

## Summary Table

| Metric | Formula | Question Answered |
|--------|---------|-------------------|
| **Sensitivity** | TP / (TP + FN) | Of actual positives, what % did we find? |
| **Specificity** | TN / (TN + FP) | Of actual negatives, what % did we find? |
| **Precision** | TP / (TP + FP) | Of predicted positives, what % are correct? |
| **Recall** | TP / (TP + FN) | Same as sensitivity |

**Note:** The full explanation of these metrics is covered in separate StatQuest videos on Sensitivity/Specificity and the Confusion Matrix.

---

*Notes based on StatQuest video transcript - this is a short musical summary video*
