# Recurrent Neural Networks (RNNs), Clearly Explained!!!

## Source Information
- **Title:** Recurrent Neural Networks (RNNs), Clearly Explained!!!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** RNN Architecture, Time Series, Sequential Data

---

## Overview

A standard Feed-Forward Neural Network is inherently static. It assumes every piece of data is completely independent. If you feed it the word "Apple", it guesses. If you feed it the word "Tree", it guesses. It has no short-term memory connecting the two words.

**Recurrent Neural Networks (RNNs)** introduce **Time** to the mathematical architecture. They possess a "Hidden State" (Memory) that loops backward, allowing them to perfectly contextualize sequential structures like Financial Stock Prices over 10 days, or the grammatical flow of spoken sentences!

---

## 1. The Problem with Standard Networks

Imagine predicting the weather on Day 3.
- Input Day 1: Sunny -> Hidden Nodes -> Output: 30% Rain.
- Input Day 2: Cloudy -> Hidden Nodes -> Output: 50% Rain.
- Input Day 3: Cloudy -> Hidden Nodes -> Output: 50% Rain.

The standard network physically cannot remember what happened on Day 1 or Day 2. It only looks at the exact current input. If Day 1 and 2 were severely cloudy, the chance of Rain on Day 3 should theoretically be 90%! But the network is completely blind to history.

---

## 2. Breaking the Box (The Unrolled Loop)

In an RNN, the Hidden Node doesn't just pass its output to the Final Prediction node. 
**It splits the wire!** 
One wire goes to the Prediction Node. The second wire literally loops backward and plugs into itself!

### Unrolling the Loop (Time Steps)
To visualize the math, we "Unroll" the loop across Time steps:

**Step 1 (Day 1):**
- Input "Sunny" enters the Day-1 Hidden Node.
- The Node calculates the math.
- It spits an Output Prediction to the user.
- It also spits a number called the **Hidden State (Memory)** directly into the Day-2 Hidden Node!

**Step 2 (Day 2):**
- Input "Cloudy" enters the Day-2 Hidden Node.
- Wait! The Day-2 node now has **TWO Inputs simultaneously**!
- It receives the literal "Cloudy" measurement, AND it receives the "Memory" number forwarded dynamically from Day 1!
- The Day-2 Hidden Node adds both numbers together, runs the Activation Function, and spits an Output Prediction that is now inherently influenced by yesterday!
- It then forwards its Memory into the Day-3 Hidden Node!

---

## 3. The Math Implementation

Because the Hidden Node now accepts two completely distinct inputs, it must possess two completely distinct Weights!

`Hidden_Math = (Current_Input * Input_Weight) + (Previous_Memory * Memory_Weight) + Bias`

Once it calculates that massive intertwined equation, it runs it through `Tanh` or `ReLU` to get the final Output for that moment in time.

```mermaid
graph LR
    A[Input Day 1] --> B((Node Day 1))
    B --> C[Prediction 1]
    B -->|Forwards Memory Data!| D((Node Day 2))
    E[Input Day 2] --> D
    D --> F[Prediction 2]
    D -->|Forwards Memory Data!| G((Node Day 3))
    H[Input Day 3] --> G
    G --> I[Prediction 3]
```

---

## 4. Backpropagation Through Time (BPTT)

Because an RNN is literally just the exact same node executing 100 times linked sequentially, the Weights are **Shared**.
The `Input_Weight` is perfectly identical for Day 1, Day 2, and Day 100.

If the RNN guesses the weather wrong on Day 100, how does backpropagation update the Weights?
It must use the Chain Rule, but the math cascades functionally backwards *through time itself*.

The Error on Day 100 triggers a Chain Rule derivative that ripples backward through the memory states of Day 99, Day 98, Day 97... entirely back to Day 1! The network calculates exactly how much tweaking `Input_Weight` would have improved the predictions across the entirety of history, and updates it gracefully.

*(Note: Because the Chain Rule cascades backward through potentially hundreds of days, it hits the Vanishing Gradient problem instantly if the activation functions are not perfectly tuned. This is why RNNs frequently suffer from short-term memory loss and "forget" the beginning of the sentence if it gets too long!)*

---

## Summary
- **RNNs** are utilized for sequential structures: Time Series, Stock Markets, and Language.
- The Hidden Node outputs a standard Prediction, AND additionally outputs a **Hidden State** Memory parameter.
- The Hidden State is forwarded spatially into the exact same node executing at Time Step + 1!
- Future predictions mathematically rely on both the Current Input and the Previous Memory!
- The algorithm calculates derivatives by tracing errors backwards physically through the timeline **(BPTT)**.
