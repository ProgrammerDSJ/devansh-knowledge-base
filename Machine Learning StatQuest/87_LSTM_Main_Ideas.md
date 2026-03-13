# Long Short-Term Memory (LSTM), Clearly Explained

## Source Information
- **Title:** Long Short-Term Memory (LSTM), Clearly Explained
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** RNNs, LSTMs, Cell States, Vanishing Gradients

---

## Overview

A standard **Recurrent Neural Network (RNN)** is theoretically perfect, but in reality, it suffers from severe "Short-Term Memory Loss" due to the **Vanishing Gradient Problem**. During Backpropagation Through Time (BPTT), the derivatives of 100 days are multiplied together. If they are tiny fractions, the network perfectly forgets Day 1 by the time it reaches Day 100.

**Long Short-Term Memory (LSTMs)** fix this structurally by completely redesigning the internal hidden node, replacing the standard math with a complex system of "Gates" that intentionally control what memories to keep and what to destroy.

---

## 1. The Conveyor Belt (Cell State)

In a standard RNN, the "Hidden State" memory is aggressively overwritten and multiplied by new weights every single day.
An LSTM splits the memory into two completely separate flows:
1. **The Hidden State (Short-Term Memory):** Identical to an RNN. 
2. **The Cell State (Long-Term Memory):** A specialized "Conveyor Belt" that runs perfectly straight across the absolute top of the node, from Day 1 to Day 100, without ever being multiplied by terrifying weights!

---

## 2. The Three Secret Gates

Because the Cell State conveyor belt is mathematically isolated, it can physically carry memories 100 days into the future without degrading! But how do we decide what gets *put* onto the belt? 

We build three internal gate-valves that operate using the **Sigmoid** function (which squishes numbers between 0 and 1).

### Gate 1: The Forget Gate
1. Takes the Current Input (Day 5) and the Previous Short-Term Memory (Day 4).
2. Runs them through a Sigmoid Curve `(0 to 1)`.
3. If it outputs `0`, the node mathematically multiplies the Long-Term Conveyor Belt by `0`, completely deleting a long-term memory!
4. If it outputs `1`, it keeps the memory perfectly untouched!

*(E.g., In NLP, if the sentence says "He ate an apple, then she", the Forget Gate detects the new subject "She", violently triggers a `0`, and explicitly deletes the gender memory of "He" from the conveyor belt!)*

### Gate 2: The Input Gate (Update Gate)
1. Takes the Current Input and Previous Short-Term Memory.
2. Runs a Tanh curve to generate a potential new "Memory Score" (e.g., `+1.8` for "Female").
3. Runs a Sigmoid curve to create a percentage filter (e.g., `50%`).
4. Multiplies them together (`+0.9`).
5. Literally physically adds the `+0.9` onto the Long-Term Conveyor Belt for the future!

### Gate 3: The Output Gate
1. Takes the newly updated Long-Term Conveyor Belt.
2. Uses the Current Input to generate a Sigmoid percentage filter.
3. Decides exactly which tiny specific piece of the massive Long-Term belt is relevant *right now*.
4. Spits that specific filtered piece out as the new Short-Term Memory for Tomorrow!

---

## 3. Why is this structurally brilliant?

The entire structural architecture of an LSTM is literally designed specifically to guarantee perfect Calculus derivatives!

When you calculate BPTT backward across 100 Days of an LSTM, the derivative travels along the Long-Term Cell State conveyor belt. Because it is connected by **Addition** rather than Multiplication, the Gradient safely flows perfectly backward across exactly 100 days without vanishing or exploding! 

The LSTM can physically remember the very first word of a 5,000-word essay!

```mermaid
graph TD
    A[Past Long-Term Memory] --- B(Forget Gate deletes old concepts)
    A[Past Short-Term Memory] ---> B
    B --- C(Input Gate adds new concepts)
    C --- D(Output Gate decides what to use Today)
    D --- E[New Long-Term Memory safely forwarded]
    D -.-> F[New Prediction output!]
```

---

## Summary
- **RNNs** biologically forget long sequences because backpropagating through 100 multiplications causes Vanishing Gradients.
- **LSTMs** invent a separate Long-Term memory track called the **Cell State**.
- The Cell State is heavily filtered by **Three Gates** (Forget, Input, Output) constructed using Sigmoid functions (`0` or `1`).
- The Cell State is updated via **Addition**, securing the Calculus derivatives and guaranteeing perfect Long-Term Memory!
