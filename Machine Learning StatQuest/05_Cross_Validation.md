# Machine Learning Fundamentals: Cross Validation

## Source Information
- **Title:** Machine Learning Fundamentals: Cross Validation
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Source ID:** 6de52689-147e-4187-8259-f96198a17e0a

---

## Overview

Cross-validation is a technique to compare different machine learning methods and get a sense of how well they will work in practice.

---

## The Problem

### Scenario
- Have data with variables like: chest pain, good blood circulation, etc.
- Want to predict if someone has heart disease
- When a new patient arrives, measure variables and predict heart disease

### Multiple Methods Available
- Logistic regression
- K-nearest neighbors
- Support vector machines
- Many more...

### The Question
**How do we decide which machine learning method is best?**

---

## What Cross-Validation Does

Cross-validation allows us to:
1. Compare different machine learning methods
2. Get a sense of how well they will work in practice

---

## The Data Split

### Two Things We Need to Do

**1. Train the Algorithm**
- Estimate parameters using some of the data
- Example: Determine the shape of the logistic regression curve
- In ML lingo: **Training** the algorithm

**2. Test the Algorithm**
- Evaluate how well the method works
- Determine if the model will categorize new data correctly
- In ML lingo: **Testing** the algorithm

---

## Bad Approach: Using All Data for Training

**Problem:** If we use all data for training, we have no data left for testing.

**Why This Fails:**
- Need to know how method works on data it **wasn't trained on**
- Reusing same data for both training and testing is bad

---

## Slightly Better: Simple Train-Test Split

### Approach
- First 75% of data → Training
- Last 25% of data → Testing

### Problem
- Compare methods by performance on test data
- **But:** Which 25% should be testing data?
  - First 25%?
  - Last 25%?
  - Middle block?

**Different splits might give different results.**

---

## Cross-Validation Solution

**Idea:** Use all blocks one at a time for testing, then summarize results.

### How It Works (4-Fold Example)

**Data divided into 4 blocks:**

**Iteration 1:**
- Training: Blocks 1, 2, 3
- Testing: Block 4
- Record performance

**Iteration 2:**
- Training: Blocks 1, 2, 4
- Testing: Block 3
- Record performance

**Iteration 3:**
- Training: Blocks 1, 3, 4
- Testing: Block 2
- Record performance

**Iteration 4:**
- Training: Blocks 2, 3, 4
- Testing: Block 1
- Record performance

### Result
- Every block is used for testing once
- Compare methods by overall performance across all iterations
- **Example:** Support vector machine performed best → Use it!

---

## Types of Cross-Validation

### K-Fold Cross-Validation
- Divide data into K blocks
- Each block gets a turn as testing data
- **4-fold:** 4 blocks
- **10-fold:** Most common in practice (10 blocks)

### Leave-One-Out Cross-Validation (Extreme Case)
- Each individual sample = one block
- Test each sample individually
- Computationally expensive for large datasets

---

## Using Cross-Validation for Tuning Parameters

### Scenario
- Some methods have **tuning parameters** (not estimated, just guessed)
- Example: Ridge regression has a tuning parameter

### Solution
- Use 10-fold cross-validation
- Try different values for the tuning parameter
- Select value that performs best across all folds

---

## Summary

| Aspect | Description |
|--------|-------------|
| **Purpose** | Compare ML methods and estimate practical performance |
| **Process** | Rotate training/testing sets across data blocks |
| **Common choice** | 10-fold cross-validation |
| **Extreme** | Leave-one-out (each sample is a block) |
| **Bonus use** | Find optimal tuning parameters |

**Key Benefit:** Every data point gets to be in the test set, providing robust evaluation.

---

*Notes based on StatQuest video transcript*
