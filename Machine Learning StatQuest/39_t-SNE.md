# StatQuest: t-SNE, Clearly Explained

## Source Information
- **Title:** StatQuest: t-SNE, Clearly Explained
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** t-SNE, Dimensionality Reduction, Clustering

---

## Overview

**t-SNE** (t-Distributed Stochastic Neighbor Embedding) is an incredibly powerful, non-linear dimensionality reduction algorithm. While PCA struggles to unfold complicated, twisted, or curved datasets in 2D, t-SNE acts like magic, clustering similar data points together into beautiful visual islands.

---

## 1. Why PCA Fails on Curved Data

If data points form a curled-up spiral or a "Swiss Roll" shape in 3D:
- PCA tries to draw straight lines (linear axes) through the data.
- When PCA squashes a spiral down into 2D, points from opposite ends of the spiral get smashed on top of each other. The structure is destroyed.

t-SNE abandons straight lines entirely. It only cares about **Local Neighborhoods**.

---

## 2. Step 1: Evaluating High-Dimensional Similarity

t-SNE looks at the data in its original chaotic 10,000-dimensional space. To define similarity, it doesn't just measure raw distance. It uses a **Normal Distribution (Gaussian)** centered on each point to calculate a "Similarity Score".

- Points close to the center of the bell curve get a massive similarity score.
- Points far away fall completely flat on the tail of the bell curve and get a score of `0.000...`.
- *Key Concept:* It scales the bell curve based on the local density. If a neighborhood is crowded, the bell curve is tight. If it's sparse, the bell curve is wide. 
- **Result:** Every point is connected to its closest neighbors, but is completely blind to points far away across the dataset.

---

## 3. Step 2: Evaluating Low-Dimensional Similarity

Now, t-SNE randomly scatters all the data points onto a 1D line (or a 2D piece of paper).

It calculates similarity scores again, but this time it uses a **t-Distribution** instead of a Normal Distribution!
*(Why? The t-Distribution has "fat tails." This seemingly minor difference solves a massive physics problem called the "Crowding Problem," preventing points from collapsing into a single black hole).*

---

## 4. Step 3: Pushing and Pulling (Gradient Descent)

We now have two sets of scores: 
1. The High-Dimensional "Truth" (Local neighbors)
2. The current 2D Map (Random scatter)

t-SNE acts like a physics simulator with springs attached between the data points.
- If two points were neighbors in the high-D space but are far apart on the 2D map... **they magnetically attract each other.**
- If two points were NOT neighbors in the high-D space but randomly landed close together on the 2D map... **they magnetically repel each other.** 

The algorithm iterates (runs Gradient Descent) step-by-step. The points slowly push and pull against each other until they settle into stable clusters!

```mermaid
graph TD
    A[Measure High-D Similarity using Gaussians] --> B[Scatter randomly on 2D map]
    B --> C[Measure 2D Similarity using t-Distribution]
    C --> D[Pull true neighbors together, Push fake neighbors apart]
    D --> E{Stable?}
    E -->|No| C
    E -->|Yes| F[Beautiful clustered islands!]
```

---

## 5. The Tuning Parameter: Perplexity

The most important setting in t-SNE is **Perplexity**.
- Perplexity basically means "How many immediate neighbors should I care about?"
- If Perplexity is too low (e.g., 2), every point just pairs up with 1 buddy and the graph shatters into tiny meaningless shards.
- If Perplexity is too high, the algorithm cares about *all* the points, blurring the clusters back together.
- Standard default: Between **5 and 50**.

### Critical Caveats of t-SNE:
1. **Distances between clusters are meaningless.** Two islands that are far apart on a t-SNE plot are not necessarily more different than two islands that are close together. t-SNE only preserves *local* structure, not *global* structure.
2. **Cluster sizes are meaningless.** t-SNE actively manipulates density.

---

## Summary
- **t-SNE** is incredible at unwinding complex, non-linear data into highly distinct visual clusters.
- It calculates high-Dimensional similarity using Gaussians, and 2-D similarity using t-Distributions.
- It pushes and pulls the points until the 2D map mathematically matches the High-D neighborhood structure.
- **Rule of thumb:** t-SNE creates beautiful pictures, but don't try to measure distances between the clusters on that picture!
