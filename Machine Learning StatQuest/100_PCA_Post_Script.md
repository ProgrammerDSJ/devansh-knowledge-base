# Principal Component Analysis (PCA) Post-Script

## Source Information
- **Title:** Principal Component Analysis (PCA) Post-Script
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PCA, SVD, Singular Value Decomposition

---

## Overview

This short post-script addresses a common point of confusion regarding how **Principal Component Analysis (PCA)** is actually mathematically calculated under the hood by modern software packages like Python's `scikit-learn` or R.

---

## 1. The Original Video's Approach (Covariance Matrix)

In the main PCA video, Josh demonstrated PCA by mathematically calculating the exhaustive **Covariance Matrix** of the dataset, and then calculating the completely abstract **Eigenvectors** and **Eigenvalues** of that specific Matrix.

- This completely mathematically perfectly describes what PCA conceptually is actually doing geometrically!
- It proves flawlessly how the variables mathematically correlate structurally together directly natively.

However... running Eigen-Decomposition natively on a massive `10,000 x 10,000` Covariance Matrix mathematically requires utterly catastrophic amounts of CPU RAM fundamentally.

---

## 2. The Production Approach (SVD)

To dramatically vastly comprehensively structurally accelerate the incredibly expensive mathematical computations purely computationally completely practically...
Almost every single literal software package mathematically entirely fundamentally utilizes **Singular Value Decomposition (SVD)** completely implicitly instead!

**What is SVD?**
SVD is a vastly completely distinct entirely completely separate mathematical Algebra algorithm that structurally factors incredibly massive matrices natively cleanly effectively successfully without physically generating the disastrous intermediate Covariance matrix identically entirely natively!

### The Result is Identical!
The math behind SVD perfectly functionally generates exactly perfectly identical PCA rotation output geometrically!
- The resulting Principal Components explicitly functionally successfully mathematically entirely match exactly totally cleanly perfectly!
- The Singular Values correctly elegantly seamlessly entirely scale securely cleanly deeply identically effectively mathematically explicitly perfectly completely closely to the exact original Eigenvalues mathematically natively cleanly simply specifically fundamentally!

---

## Summary
- The main PCA video demonstrated cleanly calculating exact PCA conceptually utilizing physically explicit **Eigenvectors** of the structurally formal **Covariance Matrix**.
- Modern Software (Python/R) perfectly accelerates the underlying math heavily bypassing the matrix physically natively intelligently cleanly entirely implicitly securely successfully fundamentally functionally by utilizing exactly flawlessly identically mathematical **Singular Value Decomposition (SVD)**!
- Both methods mathematically structurally guarantee physically identically precisely effectively seamlessly the essentially same exact cleanly totally output entirely directly!
