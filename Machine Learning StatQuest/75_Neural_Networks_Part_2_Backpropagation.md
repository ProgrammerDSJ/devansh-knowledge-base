# Neural Networks Part 2: Math and Backpropagation

## Source Information
- **Title:** Neural Networks Part 2: Math and Backpropagation
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Backpropagation, Chain Rule, Gradient Descent, Learning Rate

---

## Overview

We proved that a Neural Network is just a massive amalgamation of random Weights and Biases (`Y = wX + b`). But initially, those numbers are entirely random. How does the computer learn the *perfect* specific weights and biases needed to bend the output shape into exactly matching the training data dots?

It literally uses standard **Gradient Descent** powered by **The Chain Rule**.

---

## 1. The Starting Error (Sum of Squared Residuals)

1. Drop a training mouse (Weight `0.5g`) through the random network.
2. The random network guesses `Probability = 0.9`. The actual truth was `0`.
3. Calculate the Error! We use the standard Sum of Squared Residuals Loss Function.
   `Error = (0 - 0.9)² = 0.81`

---

## 2. Backpropagation (The Chain Rule)

To optimize the random Weight `w3` sitting deep inside the network, we must calculate precisely how much our `0.81` Error changes when we slightly nudge `w3` up.
This is exactly the **Calculus Derivative of the Error with respect to `w3`**! 

Because `w3` is nested deeply inside multiple math functions, we cannot isolate it.
We must use the **Chain Rule**, multiplying backward through the entire architectural pipeline!

### The Chain of Derivatives:
`Derivative w/r/t w3 =`
1. `(Derivative of Final Error w/r/t Final Prediction)`
2. `* (Derivative of Final Prediction w/r/t Hidden Node Activation Output)`
3. `* (Derivative of Hidden Node Activation Output w/r/t Hidden Node Initial Math)`
4. `* (Derivative of Hidden Node Initial Math w/r/t w3!)`

The computer instantaneously mathematically solves those 4 separate easy, tiny derivatives, multiplies them all together, and BAM! It spits out the exact magical slope: `-2.4`!

`w3 Gradient = -2.4`

---

## 3. The Downward Step (Learning Rate)

Now that the computer knows the exact Gradient slope of `w3` on the Error curve is `-2.4`, it applies the standard Gradient Descent equation!

`Step Size = Gradient * Learning Rate`
- Default Learning Rate is usually `0.01` or `0.001`.
- `Step = -2.4 * 0.01 = -0.024`.

We subtract `-0.024` from the random starting value of `w3`!
We have officially optimized `w3`.

---

## 4. The Loop

The computer calculates the Chain Rule Derivative for `w2`, `w1`, `b3`, `b2`, `b1`.
It upgrades *all* the weights and biases using the Learning Rate steps simultaneously.
It grabs a brand new random Training Mouse.
It pushes the mouse forward through the NEW weights.
It calculates the new Error.
It backpropagates down the Chain Rule again to find the gradients.
It steps all the weights simultaneously!

Repeat millions of times until the Error reaches 0!

```mermaid
graph TD
    A[Push Data Foward via Random Weights] --> B[Calculate Final Output Error]
    B --> C{Backpropagation}
    C --> D[Multiply derivatives backwards using the Chain Rule to find the exact Error Slope of every single Weight!]
    D --> E[Subtract Gradient * Learning Rate from the current Weight value]
    E --> F[Network is updated. Loop millions of times!]
```

---

## Summary
- A Neural Network physically learns via iterative algebraic trial and error (**Gradient Descent**).
- It calculates the precise gradients of the deeply buried weights by utilizing the Calculus **Chain Rule** backward from the output layer to the input.
- Passing the error backward through the equations is called **Backpropagation**.
- Updating the Weights using the `<Gradient * Learning Rate>` formula shrinks the output Error!
