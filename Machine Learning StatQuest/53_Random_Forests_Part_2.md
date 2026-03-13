# StatQuest: Random Forests Part 2: Missing data and clustering

## Source Information
- **Title:** StatQuest: Random Forests Part 2: Missing data and clustering
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Random Forests, Proximity Matrices, Imputation, MDS

---

## Overview

Random Forests have a secret superpower hidden under their tree branches: they can effortlessly impute (guess) Missing Data, and they can calculate the mathematical distance between any two items in existence to draw beautiful PCoA Clustering plots without using any math!

---

## 1. Missing Data (The Rough Guess)

Imagine your training dataset is plagued by `NaN` values. Random Forests need numbers.

**Step 1:** The algorithm looks at the missing value (e.g., the Weight of Mouse 4, who has Heart Disease).
**Step 2:** It calculates the Mean Average Weight of every *other* mouse in the dataset that *also* has Heart Disease.
**Step 3:** It stuffs that number into Mouse 4's empty slot as a "Rough Guess." 

It does this for every single missing value, then builds a Random Forest.

---

## 2. Refining the Guess (Proximity Matrices)

Now that we have a fully built Random Forest (using the rough guesses), we refine it!

1. Run all the training data through the Forest.
2. If Mouse 4 and Mouse 27 both end up stuck in the exact same Leaf Node on Tree #1, the Forest says: *"They must be highly similar!"*
3. The Forest adds +1 to their "Proximity Score."
4. Run them through all 1,000 trees. If they end up in the same leaf in 900 of the 1000 trees, their Proximity Score is 90%
5. The Forest calculates the Proximity Score for **every single pair of mice in the dataset**, generating a massive grid of numbers called a **Proximity Matrix**.

### Recalculating the Imputation
The Forest grabs Mouse 4's empty Weight value again. But this time:
- Instead of using the raw Average Weight of *all* diseased mice...
- It calculates a **Weighted Average**. It heavily prioritizes the weights of mice that have a massive Proximity Score with Mouse 4!
- The guess is now incredibly accurate!
- It builds a brand new Random Forest using the refined guesses, generates a new Proximity Matrix, refines the guesses again... looping until the numbers stop changing.

---

## 3. Visualizing with PCoA/MDS

Wait... a "Proximity Matrix" is literally just a grid telling us exactly how close every item is to every other item.
That means it is a **Similarity / Distance Matrix**!

We don't have to output probabilities. We can immediately subtract the Proximity Scores from 1, feed the entire grid straight into an **MDS / PCoA algorithm**, and instantly crush our high-dimensional data into a beautiful 2D scatterplot!

```mermaid
graph TD
    A[Raw Data] --> B[Run through Random Forest]
    B --> C[Count how often two mice land in the same Leaf Node]
    C --> D[Compile counts into a Proximity Matrix]
    D --> E[Subtract scores from 1 to create Distances]
    E --> F[Run Classical MDS algorithm]
    F --> G[Beautiful 2D Clusters without any Euclidean Math!]
```

---

## Summary
- Random Forests naturally calculate the "Similarities" of everything flowing through them by tracking how frequently two items land inside the exact same Leaf nodes.
- This creates a **Proximity Matrix**.
- The Proximity Matrix is used as a weighted guide to powerfully **Impute missing data**.
- The Proximity Matrix can be fed directly to **MDS / PCoA** to generate 2D scatterplots of complex tabular data!
