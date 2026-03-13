# Support Vector Machines Part 3: The Radial (RBF) Kernel

## Source Information
- **Title:** Support Vector Machines Part 3: The Radial (RBF) Kernel
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** RBF Kernels, Infinite Dimensions, Hyperparameters

---

## Overview

The Polynomial Kernel is brilliant, but it relies on finding discrete, integer dimensions (2D, 3D, 4D). What if the data overlaps so badly that no finite dimension can separate it?

Enter the **Radial Basis Function (RBF) Kernel**, which mathematically calculates relationships in **Infinite Dimensions** simultaneously. 

---

## 1. The RBF Formula

The RBF formula calculates the relationship between two dots (`A` and `B`):

`Kernel = e ^ [ -gamma * (Distance between A and B)² ]`

- **Distance:** The literal geometric physical distance between Mouse A and Mouse B.
- **gamma (γ):** The Hyperparameter you get to tune! It dictates how heavily the distance impacts the outcome.

---

## 2. High vs Low Similarity

Let's plug numbers into the formula!

### Scenario 1: The Dots are practically sitting on top of each other!
- The distance between them is `0.001`.
- The equation becomes `e^ (0)`.
- `e^0 = 1`.
- The mathematical result is **1.0** (Perfectly identical/similar!)

### Scenario 2: The Dots are thousands of miles apart!
- The distance between them is `99,999`.
- The equation creates a massive negative exponent `e^ (-9,000,000)`.
- A massive negative exponent mathematically approaches **0**.
- The result is **0.0** (Absolutely no relationship at all!)

### The Conclusion:
The RBF Kernel acts exactly like a localized Gravity Well.
If a new Mystery Dot is dropped completely on top of an existing dot, it perfectly copies that exact dot's classification. If you drop the Mystery Dot exactly halfway between a Red Cluster and a Blue Cluster, it calculates the gravity of both. If it is 1 inch closer to the Red Cluster, the Red probability rapidly spikes to `0.9` and the Blue probability collapses to `0.1`!

---

## 3. How does this use Infinite Dimensions?

This ties into complex Calculus Taylor Series expansions. 

Because the RBF formula utilizes `e^x` (Euler's Number), the Taylor Series expansion of `e^x` is literally infinite!
`e^x = 1 + x + x²/2! + x³/3! + x⁴/4! ... infinitely forever!`

Because the formula mathematically expands outwards into infinite unique exponents, the Support Vector Machine is genuinely mathematically slicing through an Infinite Dimensional space! It just doesn't crash the computer because, again, the Kernel Trick compresses the entire infinity down into the single fast computation of `e^(-Distance²)`.

---

## 4. Tuning Gamma

Gamma determines the size of the "Gravity Well" drawn around each dot.

- **Large Gamma (10):** The Gravity Well is extremely tight. As soon as you step 1 millimeter away from a training dot, the similarity instantly drops to 0. This causes horrific Overfitting. The boundary line violently wraps tightly around every single dot individually like saran wrap.
- **Small Gamma (0.1):** The Gravity Well is incredibly wide and smooth. Two dots can be far apart and still exert influence on each other. This creates a beautifully massive, smooth, sweeping boundary line spanning the entire scatterplot!

```mermaid
graph TD
    A[RBF Formula e^-gamma*d^2] --> B[Taylor Series expands e^x backwards infinitely]
    B --> C[Data is plotted in infinite dimensions instantly!]
    C --> D{What is Gamma?}
    D -->|Large| E[Saran wrap around individual dots Extreme Overfit]
    D -->|Small| F[Wide smooth boundaries Extreme Generalization]
    E --> G[Use Cross-Validation to hunt down the perfect Gamma!]
    F --> G
```

---

## Summary
- **The RBF Kernel** scales similarity from `1` (identical) to `0` (far apart).
- Because it relies on `e^x`, the Taylor Series expansion proves it operates in **Infinite Dimensions** simultaneously.
- **Gamma** controls the size of the similarity influence radius.
- Small gammas construct beautiful, broad, generalizing boundary shapes!
