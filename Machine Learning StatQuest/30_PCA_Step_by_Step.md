# StatQuest: Principal Component Analysis (PCA) Step-by-Step

## Source Information
- **Title:** StatQuest: Principal Component Analysis (PCA), Step-by-Step
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PCA, Dimensionality Reduction, SVD

---

## Overview

Principal Component Analysis (PCA) is an algorithm that takes a dataset with a massive amount of variables (Dimensions) and smashes them down into two or three variables so that we can graph them on a 2D screen! It helps us visualize similarities and differences of high-dimensional data.

---

## 1. The Core Concept (Finding the Best Line)

Imagine we have data on 2 axes: X (Gene 1) and Y (Gene 2). 

1. **Center the Data**: We calculate the exact center of our data cloud and shift it so the center sits right at the origin `(0,0)`.
2. **Spin the Line (PC1):** We place a line through the origin, and spin it around. We want to find the angle where the data points (when projected perpendicularly onto the line) are as **spread out** as possible!
   - This line of Maximum Variance is called **Principal Component 1 (PC1)**. 
3. **Add the next orthogonal line (PC2):** We draw a second line that's exactly 90-degrees perpendicular to PC1. This is **Principal Component 2 (PC2)**.

```mermaid
graph LR
    A[Raw Data] --> B[Center at 0,0]
    B --> C[Find line with largest data spread]
    C --> D[That's PC1!]
    D --> E[Draw a line 90 degrees to PC1]
    E --> F[That's PC2!]
```

---

## 2. Using the Components to Plot Data

Once we have our two new lines (PC1 and PC2) crossing through our data cloud...
We literally grab those lines, tilt our heads, and make them the new X and Y axes on a flat piece of paper!

The data points are mapped onto these new axes. 
- Points that are close together on the PCA graph have similar overall traits.
- Points that are far apart are very different.

---

## 3. What the Components Actually Mean

PC1 represents the specific combination of variables that accounts for the **most variation** in the dataset.
PC2 represents the next most variation.

### The Math behind PC1:
PC1 takes the form of a mathematical recipe (a linear combination).
`PC1 = (0.91 × Gene1) + (0.42 × Gene2)`

The numbers `0.91` and `0.42` are called the **Loading Scores**. 
Because Gene1 has a loading score of 0.91 (which is huge), Gene1 is heavily responsible for pushing the points apart along the PC1 axis! If two points are far apart on the X-axis (PC1) of a PCA plot, it's highly likely they have vastly different Gene 1 numbers.

---

## 4. Scaling Up to 10,000 Dimensions

If we have 3 Genes, we draw PC1 (max variance). We draw PC2 perpendicular to it. We draw PC3 perpendicular to BOTH of them!

If we have 10,000 Genes... we just use advanced linear algebra (**Singular Value Decomposition - SVD**) to mathematically compute 10,000 dimensions of perpendicular lines!

### The Scree Plot
Because PC1 captures the *most* variance, and PC2 captures the *second most*... we can plot a bar chart called a Scree plot.
- PC1 might account for `60%` of all the differences in the 10,000 variables.
- PC2 might account for `30%`.
- The remaining 9,998 Principal Components account for `10%`.

If PC1 and PC2 account for 90% of the variance, we can just throw away the other 9,998 components, draw a 2D graph of PC1 and PC2, and confidently know we are seeing an accurate representation of the 10,000-dimensional truth!

---

## Summary
- **PCA** takes high-dimensional data and smashes it down into 2D or 3D axes (Principal Components).
- **PC1** is the line that captures the Maximum Variance (data spread).
- **Loading Scores** tell us which original variables are driving the differences along PC1.
- A **Scree Plot** proves whether plotting just PC1 and PC2 is actually enough to capture the truth of the dataset.
