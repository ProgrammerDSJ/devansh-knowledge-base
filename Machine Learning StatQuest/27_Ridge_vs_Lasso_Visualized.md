# Ridge vs Lasso Regression, Visualized!!!

## Source Information
- **Title:** Ridge vs Lasso Regression, Visualized!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Regularization Geometry, 3D Visualization

---

## Overview

To understand *WHY* Lasso can shrink parameters to exactly 0 while Ridge only shrinks them close to 0, we have to look at the geometry of the optimization penalties in 3D space!

---

## 1. The Visualization of Least Squares

Imagine a 3D graph where:
- X-axis is the Slope for Variable 1.
- Y-axis is the Slope for Variable 2.
- Z-axis (height) is the **Sum of Squared Residuals** (The Error).

The Error forms a giant, 3D curved bowl. 
- The very bottom tip of the bowl is the **Global Minimum**.
- To minimize the error, standard Least Squares simply finds the exact X and Y coordinates at the bottom center of the bowl.

---

## 2. Visualizing the Penalties from Above

Now let's look at it from a Top-Down view (a contour plot), like looking down at a topology map of a valley! We can also graph the "Penalty Limits" imposed by `λ` as shapes on the floor. 

The optimization algorithm must find the lowest point in the bowl that *also touches the penalty shape*.

---

## 3. The Ridge Regression Geometry (The Circle)

Because Ridge penalizes the `Slope squared` (`x² + y²`), the penalty region on the floor is a perfect **Circle** centered around (0,0).

- The error bowl expands outward in an oval shape.
- When the oval error bowl expands from its center minimum to touch the Penalty Circle, it almost never touches exactly on the X-axis or Y-axis. It touches somewhere on the smooth curved edge of the circle (e.g., X=0.3, Y=1.2).
- Because it doesn't touch the axes, neither variable is forced to exactly 0! Both variables just get smaller.

---

## 4. The Lasso Regression Geometry (The Diamond)

Because Lasso penalizes the `Absolute Value` (`|x| + |y|`), the penalty region on the floor is a perfect **Diamond** centered around (0,0).

- The Diamond has sharp, pointy corners that sit specifically on the X-axis and Y-axis!
- When the oval error bowl expands outward to touch the Diamond, it is highly likely to bump into one of those sharp pointy corners first!
- If the bowl touches the point on the Y-axis, it means X is exactly 0!

```mermaid
graph TD
    A[Penalty Shape] -->|Ridge: x² + y²| B(The shape is a Circle)
    A -->|Lasso: |x| + |y|| C(The shape is a Diamond)
    B --> D[Smooth edges means X and Y rarely hit 0]
    C --> E[Sharp corners poke the error bowl on the axes]
    E --> F[Forces variables to Exactly 0!]
```

---

## Summary
- The math of squaring parameters `x² + y²` creates Circular penalty borders in geometric space.
- The math of absolute values `|x| + |y|` creates Diamond penalty borders with sharp corners.
- These sharp corners are aligned along the 0-axes. Therefore, when optimization hits the corners, it deletes variables from the model!
