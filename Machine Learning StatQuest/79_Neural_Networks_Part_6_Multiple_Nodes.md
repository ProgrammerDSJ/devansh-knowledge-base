# Neural Networks Part 6: Multiple Inputs and Outputs

## Source Information
- **Title:** Neural Networks Part 6: Multiple Inputs and Outputs
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** High-Dimensional Networks, Fully Connected Layers, SoftMax Backpropagation

---

## Overview

We have meticulously traced the exact mathematics of a basic Neural Network. But what happens to the math when the Network expands into a massive grid of multiple Inputs, dozens of Hidden Layers, and multiple Outputs? The fundamental Calculus remains identical!

---

## 1. The Structure Expansion

Imagine a medical dataset predicting whether a patient is `Healthy`, has `Heart Disease`, or has a `Stroke`.

We are passing **3 Inputs** simultaneously:
1. Weight (`12g`)
2. Blood Pressure (`110`)
3. Age (`45`)

We have **1 Hidden Layer** composed of **2 Hidden Nodes**.
Because the network is **Fully Connected (Dense)**, every single Input must physically connect an equation line straight to every single Hidden Node!
- Input 1 connects to Node 1 via `Weight_1`.
- Input 1 connects to Node 2 via `Weight_2`.
- Input 2 connects to Node 1 via `Weight_3`... etc.

There are exactly 6 Lines (and 6 isolated Weights) just in that single gap!

---

## 2. Calculating the Hidden Node Output

The math is not scary! It mathematically stacks.
Instead of `(w * x) + b`, we just add them all up simultaneously!

`Hidden Node 1 Score = (Input1 * w1) + (Input2 * w3) + (Input3 * w5) + Bias_1`
- `(12 * -2.5) + (110 * 0.1) + (45 * -0.9) + 40 = -19.5`

Pass `-19.5` through the `ReLU` Activating Function:
`max(0, -19.5) = 0`!

Hidden Node 1 officially outputs `0`. We repeat the identical massive summation for Hidden Node 2. Let's pretend it evaluates to exactly `3.2`. 

---

## 3. Passing to the Output Layer

We do the same thing again!
Because we have 3 output dimensions (`Healthy`, `Heart Disease`, `Stroke`), each of the 2 Hidden Nodes connects to all 3 Output Nodes!
(6 brand new Weights)!

- `Healthy Score = (Hidden1 (0) * w7) + (Hidden2 (3.2) * w8) + Final_Bias_1`

We generate three final raw mathematical scores for the Final Nodes!

---

## 4. The SoftMax and Backpropagation

Because we have 3 distinct Outputs, we must wrap them with the **SoftMax Function** to force the sum to exactly `100% Probability`. We then calculate exactly how wrong those probabilities were using the **Cross-Entropy Loss Function**.

### The Backpropagation Twist:
When updating a buried parameter like `w3` using the Chain Rule, the calculus explodes into a sprawling tree.
Because it's Fully Connected, changes in `w3` ripple through the Hidden Node, which subsequently ripples into *ALL THREE* Output nodes simultaneously!

The Calculus Derivative doesn't just trace a single backward line anymore. It calculates the backpropagated error cascading backwards from **Output 1**, and physically adds it to the error cascading backwards from **Output 2**, and adds it to **Output 3**!

```mermaid
graph LR
    A[Input Weight] --> B((Hidden Node 1))
    E[Input BP] --> B
    F[Input Age] --> B
    A --> C((Hidden Node 2))
    E --> C
    F --> C
    B --> H{Output: Healthy}
    B --> I{Output: Disease}
    B --> J{Output: Stroke}
    C --> H
    C --> I
    C --> J
```

---

## Summary
- **Fully Connected (Dense)** networks draw a straight geometric line (Weight equation) connecting every single previous node to every single subsequent node.
- The input to a Hidden Node is just the massive summation of all the `(w * x)` equations pointing at it!
- **Backpropagation** in dense networks requires algebraically adding together all the separated backward-cascading errors coming from the various completely isolated Output paths!
