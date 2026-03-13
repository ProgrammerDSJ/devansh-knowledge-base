# RNNs in PyTorch

## Source Information
- **Title:** RNNs in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, Sequential Data, `nn.RNN`

---

## Overview

This video converts the conceptual geometric structure of an RNN into literal PyTorch syntax, demonstrating exactly how memory (hidden states) are passed across the time-based loop.

---

## 1. Defining the RNN Layer

In PyTorch, the standard `nn.Linear` fully-connected layer physically cannot maintain memory arrays internally. We must initialize a specialized recurrent module.

```python
import torch
import torch.nn as nn

class MyRNN(nn.Module):
    def __init__(self):
        super().__init__()
        
        # Define the RNN Layer!
        # input_size=1: We feed it 1 number at a time (e.g., Today's Price)
        # hidden_size=16: The 'Memory State' contains 16 complex numbers
        # batch_first=True: The Shape of our Tensor dictates the Batch is the 0th dimension
        self.rnn = nn.RNN(input_size=1, hidden_size=16, batch_first=True)
        
        # Define the Final Output Layer
        # It takes the 16 complex Memory values and compresses them down into 1 single Prediction!
        self.output = nn.Linear(16, 1)
```

---

## 2. Formatting the Time-Series Tensor

The core difference between generic PyTorch and RNNs is **Tensor Dimensionality**.
A standard Image Tensor has the shape `(Batch_Size, Pixels)`. (e.g., `(32, 784)`).

An RNN requires a 3D Tensor! It requires **Time**.
The Shape MUST perfectly be: `(Batch_Size, Sequence_Length, Input_Features)`.

Example: Predicting Stock Prices over 5 days.
- **Batch Size:** We process 32 different company stocks at once.
- **Sequence Length:** 5. (Day 1, Day 2, Day 3, Day 4, Day 5).
- **Input Features:** 1. (Just the raw closing price).
- The Tensor Shape is `(32, 5, 1)`.

If you accidentally pass a 2D Tensor, the `nn.RNN` module instantly crashes!

---

## 3. The `forward()` Pass (Unrolling the Loop)

The most incredible feature of PyTorch's `nn.RNN` module is that you **do not manually write a `for` loop to unroll time!**

If you feed the entire 5-Day Tensor `(32, 5, 1)` into the `self.rnn()` layer all at once, the C++ engine physically intercepts the 5 days, automatically spins up an internal hidden `for` loop, passes Day 1, calculates the hidden memory, forwards the memory automatically to Day 2, calculates Day 2... and completes the entire sequence instantaneously!

```python
    def forward(self, x):
        
        # Pass the 5-day Tensor into the RNN.
        # The RNN gracefully spits out TWO objects automatically:
        # 1. 'rnn_out': The complex 16-number hidden state output for EVERY SINGLE DAY.
        # 2. 'final_memory': The exact 16-number memory state at exactly the Final Day.
        
        rnn_out, final_memory = self.rnn(x)
        
        # We only want to predict the price for Tomorrow!
        # We only care about the hidden state of the Final Day in the sequence.
        # The 'final_memory' shape is (1, batch_size, 16). We must squeeze the arbitrary 1 off!
        
        final_memory = final_memory.squeeze(0)
        
        # Pass that final memory state across the dense Final Output Weights!
        prediction = self.output(final_memory)
        
        return prediction
```

---

## 4. BPTT Optimization

Because the `self.rnn()` command seamlessly linked the math of Day 1 entirely forward to Day 5, the standard Calculus engine automatically handles it!

The Training Loop is literally identically untouched!
1. `predictions = model(time_tensor)`
2. `loss = loss_fn(predictions, actual_price_day_6)`
3. `loss.backward()`

When `backward()` triggers, PyTorch inherently senses the recurrent `nn.RNN` structure blocking the path and automatically calculates the insanely mathematically complex **Backpropagation Through Time (BPTT)** spanning 5 days backward flawlessly!

---

## Summary
- A PyTorch RNN replaces `nn.Linear` with **`nn.RNN()`**.
- The Input Data must be rigorously re-dimensioned into a 3D Tensor combining **(Batch, Time_Sequence, Features)**.
- The `nn.RNN` command automatically executes the sequential unrolling of time internally and spits out a specialized **Final Memory Context State**.
- The Memory Context is pushed across a final Output Node to generate the prediction for Tomorrow!
