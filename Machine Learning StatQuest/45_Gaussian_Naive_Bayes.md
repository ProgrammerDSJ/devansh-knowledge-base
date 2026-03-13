# Gaussian Naive Bayes, Clearly Explained!!!

## Source Information
- **Title:** Gaussian Naive Bayes, Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Classification, Normal Distributions, Continuous Math

---

## Overview

Standard Naive Bayes is designed for counting discrete data (like integers or "how many times did a word appear"). But what if we want to build a rapid Naive Bayes classifier using **continuous numbers**, like Mouse Weight, Height, and Blood Pressure?

We use **Gaussian Naive Bayes**.

---

## 1. The Problem with Continuous Data

In standard Naive Bayes, we calculate probability by counting. 
- *Fraction of Spam emails containing "money" = 50 / 100 = 0.50.*

If we receive a new Mouse that weighs exactly `12.3523` grams, we can't look at our training data and ask "What fraction of Normal mice weigh exactly 12.3523 grams?" The fraction would be zero, because nobody weighs exactly 12.3523.

---

## 2. The Gaussian Solution (The Bell Curve)

Instead of counting fractions, we use the properties of a **Normal Distribution** (Gaussian Distribution).

### Step 1: Model the Training Data
1. Calculate the Mean weight of the Normal mice.
2. Calculate the Standard Deviation of the Normal mice.
3. Draw a smooth Bell Curve over that data using those two numbers!
4. Do the exact same thing to draw a separate Bell Curve over the Mutant mice group.

### Step 2: Extracting Likelihood
When our new Mystery Mouse arrives (Weight = 12.3523), we plot `x = 12.3523` on the graph.
- We draw a vertical line straight up until it hits the **Normal Mouse Curve**. We look at the Y-axis. The Likelihood score is `0.02`.
- We draw a vertical line until it hits the **Mutant Mouse Curve**. We look at the Y-axis. The Likelihood score is `0.90`.

---

## 3. The Math Workflow

Once we extract those Y-axis numbers from the Bell Curves, we just plug them into the exact same multiplication equation we used in standard Naive Bayes!

1. Likelihood that Weight is 12.3523 given Normal: `0.02`
2. Likelihood that Height is 4.1 given Normal: `0.15`
3. Likelihood that Blood Pressure is 120 given Normal: `0.30`
4. Base Rate of Normal Mice: `0.50`

`Total Score for Normal = 0.50 * 0.02 * 0.15 * 0.30 = 0.00045`

Calculate the same Total Score using the Y-axis numbers from the Mutant Bell Curves. The highest score wins!

```mermaid
graph TD
    A[New Mouse: Weight 12g, Height 4cm] --> B[Map variables onto the drawn Bell Curves]
    B --> C[Extract Y-axis Likelihoods]
    C --> D[Multiply all Y-axis numbers together for Group A]
    C --> E[Multiply all Y-axis numbers together for Group B]
    D --> F{Compare}
    E --> F
    F --> G[Categorize based on Highest Multiplication Score!]
```

---

## 4. Why is this useful?

Gaussian Naive Bayes is essentially lightning-fast logic. 
Because it only requires calculating the Mean and Standard deviation of the training data columns, it can be trained on a CSV file with 50 million rows almost instantly. The resulting mathematical calculation to predict a new value is a simple, ultra-fast algebraic function. 

While Random Forests or XGBoost might give slightly better accuracy on continuous data, Gaussian Naive Bayes will finish training in milliseconds on a weak laptop.

---

## Summary
- **Gaussian Naive Bayes** adapts the Naive Bayes algorithm to handle continuous decimal data.
- It fits a **Bell Curve** to the variables based on Mean and Standard Deviation.
- When categorizing new data, it grabs the exact Y-axis height from the curves.
- It multiplies those Y-axis heights together to generate the final classification score!
