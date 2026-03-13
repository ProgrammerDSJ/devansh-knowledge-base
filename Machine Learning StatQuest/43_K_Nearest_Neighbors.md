# StatQuest: K-nearest neighbors, Clearly Explained

## Source Information
- **Title:** StatQuest: K-nearest neighbors, Clearly Explained
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** KNN algorithm, Supervised Learning, Classification

---

## Overview

**K-Nearest Neighbors (KNN)** is arguably the simplest machine learning algorithm in existence. It requires almost zero training time, no complex math formulas like Sigmoid curves, and it is highly intuitive to human reasoning.

---

## 1. The Core Idea

If it looks like a duck, and quacks like a duck, it's probably a duck.

**The Scenario:**
Imagine a 2D scatterplot graph mapping the Weight and Length of two types of animals:
- A cluster of Dogs.
- A cluster of Cats.

A complete mystery animal appears on the graph at coordinate `(14, 12)`. What is it?

**The KNN Solution:**
Look at its closest neighbors on the graph!
- If the 3 closest dots to the mystery animal are all Dogs... then the mystery animal is almost certainly a Dog.
- If the 3 closest dots are 2 Cats and 1 Dog... then the majority vote says it's a Cat!

---

## 2. The Logic of "K"

The tuning parameter for this algorithm is **K**. It dictates exactly how many neighbors the algorithm is allowed to look at to take the vote.

- **K = 1:** The mystery point just copies the label of the single closest point. (Highly susceptible to outliers/noise!)
- **K = 3:** Let the 3 closest points take a democratic vote.
- **K = 11:** Let the 11 closest points take a vote.

### Choosing the right K
We use 10-fold Cross-Validation!
1. Feed the training data into the algorithm.
2. Test K=1, K=2, K=3... K=20.
3. Plot the error rate for each K value.
4. Pick the K value that resulted in the lowest error rate on testing data. (Usually an odd number like 5, 7, or 11 to prevent 50/50 tie votes!)

```mermaid
graph TD
    A[New Data Point Appears] --> B[Calculate Distance to all other points]
    B --> C{What is K?}
    C -->|K=5| D[Find the 5 shortest distances]
    D --> E[Look at labels: e.g. 4 Cats, 1 Dog]
    E --> F[Output Prediction: Cat!]
```

---

## 3. The Math (Distance Metrics)

How does a computer know what "Closest" means? It uses the Pythagorean theorem!

**Euclidean Distance:**  
`Distance = sqrt( (X2 - X1)² + (Y2 - Y1)² )`

If you have 10,000 dimensions (genes), the math is identically easy:  
`Distance = sqrt( (Gene1_Diff)² + (Gene2_Diff)² ... + (Gene10000_Diff)² )`

*(Important: Because KNN uses raw distance math, you absolutely MUST scale your data so units like Grams and Millimeters don't ruin the distance calculation, just like in PCA!)*

---

## 4. The Downsides of KNN

It sounds perfect, but why don't we use it for everything?
1. **Prediction time is slow:** When drawing a Logistic Regression S-Curve, predicting a new person takes 0.001 seconds (you just plug exactly one number into the curve equation). But in KNN, the computer literally must re-calculate the distance to *every single point in the entire dataset* just to classify one new item! If you have a billion rows of data, predicting one thing takes forever.
2. **Missing Data is fatal:** You can't calculate distance if an X or Y coordinate is missing.

---

## Summary
- **KNN** classifies new data points by taking a democratic majority-vote of the `K` closest training points.
- You find the perfect `K` using Cross-Validation.
- Remember to standardize/scale your data beforehand because the algorithm is heavily dependent on literal Euclidean distance measurements!
