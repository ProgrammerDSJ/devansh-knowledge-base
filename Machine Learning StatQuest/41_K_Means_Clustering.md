# StatQuest: K-means clustering

## Source Information
- **Title:** StatQuest: K-means clustering
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Unsupervised Learning, K-Means Clustering

---

## Overview

Unlike Hierarchical Clustering which builds a comprehensive tree of relationships from the bottom-up, **K-Means Clustering** takes a top-down approach. You tell the computer exactly how many clusters (K) you want it to find, and it mathematically groups the data into those K distinct buckets.

---

## 1. The Goal of K-Means

If we have a scatterplot of Mice (Gene 1 vs Gene 2), our goal is to identify distinct subgroups of mice.

Because K-Means is **Unsupervised Learning**, we do not provide "labels" (like Normal or Mutant). We just tell the computer: *"Hey, find me `K=3` separate groups of mice based purely on how close together they are."*

---

## 2. The Algorithm (Step-by-Step)

The K-Means algorithm is incredibly elegant, utilizing a randomized iterative process.

### Step 1: Initialization (The Random Guess)
If we want to find 3 clusters (`K=3`), the computer drops 3 completely random colored dots (Centroīds) onto the graph.
- Red Dot
- Blue Dot
- Green Dot

### Step 2: Assign Points to Nearest Centroid
The computer measures the distance from every single mouse to all three random colored dots.
Every mouse is temporarily "assigned" to whatever colored dot it is currently closest to.
- Example: 10 mice are closest to Red, 5 to Blue, 12 to Green.

### Step 3: Move the Centroid to the Mean!
Look at the 10 mice that were assigned as "Red". The computer calculates the exact geometric center (the **Mean**) of those 10 mice.
It then physically picks up the Red Dot, and drops it precisely at that newly calculated center point. It repeats this for Blue and Green.

### Step 4: Repeat until frozen
Because the Red, Blue, and Green dots just moved to new locations, the distances have changed! 
- Re-measure every mouse to the new centroid locations.
- Re-assign colors (some mice might switch from Red to Blue).
- Re-calculate the Mean center of the new groups.
- Move the dots again.

The algorithm loops Steps 2 and 3 continuously. Eventually, the colored dots will land in the exact mathematical center of real data clusters, and no mice will switch colors on the next loop. **The clusters have stabilized!**

```mermaid
graph TD
    A[Randomly drop K centroids] --> B[Assign data points to closest centroid]
    B --> C[Calculate the Mean of assigned points]
    C --> D[Move the centroid to that Mean]
    D --> E{Did any data points switch cluster?}
    E -->|Yes| B
    E -->|No| F[BAM! K-Means Clustering is complete!]
```

---

## 3. The Problem with the Random Start

Because Step 1 drops the centroids completely randomly, sometimes they land in terrible locations (e.g., all 3 centroids land crowded in the very top-left corner). This can cause the algorithm to get stuck in local minimums and draw incorrect cluster boundaries.

**The Solution:**
Statistical software automatically runs the *entire* K-Means algorithm dozens of times in the background (each with a different random starting point). It compares the total Variance (Error) inside the final clusters of all the different attempts, and only presents you with the absolute best result!

---

## 4. How to choose K? (The Elbow Method)

What if you don't know how many clusters exist? Should K=2 or K=10?

We test multiple values of `K`. 
We plot the "Total Variation within the clusters" on the Y-axis against the `K` value on the X-axis.

- If K=1, the variation is massive!
- If K=2, the variation drops sharply.
- If K=3, the variation drops sharply again.
- If K=4, K=5, K=6, the variation only drops by tiny microscopic amounts.

The resulting line graph looks like a Human Arm. The optimal number of clusters is the point where the arm bends (The "Elbow")—which in this example would be **K=3**!

---

## Summary
- **K-Means** groups unlabeled data into distinct categories. 
- You specify `K` (the number of clusters).
- The algorithm drops `K` random points -> Assigns colors -> Moves points to the center average of the colors -> Repeats until stabilized.
- Use the **Elbow Method** line graph to mathematically prove whether you should use K=2, K=3, K=4, etc.!
