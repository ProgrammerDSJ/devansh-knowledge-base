# StatQuest: MDS and PCoA

## Source Information
- **Title:** StatQuest: MDS and PCoA
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Multi-Dimensional Scaling, PCoA, Distance Matrices

---

## Overview

Principal Coordinate Analysis (PCoA) and Multi-Dimensional Scaling (MDS) are conceptually almost identical to PCA. They produce 2D scatterplots of high-dimensional data. However, they are used when you *don't have* the raw variables, and instead *only have a Distance Matrix*.

---

## 1. PCA vs PCoA/MDS

### PCA Requires Raw Feature Data:
To run PCA on Mice, you need a spreadsheet filled with raw numbers:
- Mouse 1: 10g Weight, 12cm Length, 3cm Tail...
- Mouse 2: 15g Weight, 14cm Length, 4cm Tail...
*(PCA calculates Covariance from these raw features).*

### PCoA/MDS Requires Distance/Similarity Data:
Sometimes, it's impossible to measure "raw features."
For example, comparing DNA sequences or full genomes. You can't put a genome on an X/Y axis. But you CAN run an algorithm to calculate that **Mouse 1 is 80% similar to Mouse 2**.

If all you have is a grid (Distance Matrix) showing how far apart every item is from every other item, you cannot run standard PCA. You must run **PCoA / MDS**.

---

## 2. Multi-Dimensional Scaling (MDS) vs PCoA

- **MDS (Multi-Dimensional Scaling):** This is the massive umbrella category. Any algorithm that takes a Distance Matrix and draws a 2D map.
- **PCoA (Principal Coordinate Analysis):** The most popular flavor of MDS. Also known as "Classical MDS."

*(Note: If the Distance Matrix you feed into PCoA was originally calculated using standard Euclidean distance from raw data, the output PCoA graph will be visually 100% identical to a PCA graph!)*

---

## 3. How PCoA Works (Intuition)

Imagine looking at a mileage chart on the back of a road map for cities in the USA.
- NY to LA: 2,444 miles
- NY to Chicago: 711 miles
- LA to Chicago: 1,745 miles

You have NO GPS coordinates (no features), only distances.
PCoA looks at all these distances simultaneously and mathematically reverse-engineers a 2D scatterplot of the United States! It reconstructs the X/Y axes purely from the distances between points!

```mermaid
graph TD
    A[Raw Tabular Data] -->|Run PCA| C(2D Scatterplot)
    B[Distance/Similarity Matrix] -->|Run PCoA/MDS| C
```

---

## 4. Beyond Classical MDS (Non-Metric MDS)

PCoA ("Classical MDS") tries to preserve the exact numeric distances on the graph. If two items are 100 distance apart, they should be 100 units apart on the graph.

**Non-Metric MDS (nMDS)** is another popular flavor under the umbrella.
- It doesn't care about the *exact* numbers. It only cares about the *Rank Order*.
- If Item A is closer to B than it is to C, the final graph just makes sure A is closer to B than C, ignoring exactly *how* far. This creates incredibly robust graphs when data is messy or non-linear!

---

## Summary
- Use **PCA** when you have a spreadsheet filled with standard Columns and Rows containing numeric measurements.
- Use **MDS/PCoA** when you only have a Matrix showing the distances/similarities between items (like DNA alignments or City Mileage charts).
- They both do the exact same thing: Crush confusing high-dimensional realities into a beautiful 2D scatterplot.
