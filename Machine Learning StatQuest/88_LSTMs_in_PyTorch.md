# LSTMs in PyTorch

## Source Information
- **Title:** LSTMs in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, Sequence Modeling, `nn.LSTM`

---

## Overview

Replacing a generic RNN with an LSTM in PyTorch is conceptually identical. The coding structure is perfectly matching, but the Output Tensors dramatically expand because the `nn.LSTM` module must physically return both Memory States concurrently at all times!

---

## 1. Defining the LSTM Layer

```python
import torch
import torch.nn as nn

class MyLSTM(nn.Module):
    def __init__(self):
        super().__init__()
        
        # We replace nn.RNN entirely!
        # input_size=1: Time series continuous numbers.
        # hidden_size=16: The 'Short-Term Memory' contains 16 features.
        # Interestingly, PyTorch forcefully identically matches the Long-Term Cell State to 16 features automatically!
        
        self.lstm = nn.LSTM(input_size=1, hidden_size=16, batch_first=True)
        self.output = nn.Linear(16, 1)
```

---

## 2. Formatting the Time-Series Tensor (Again!)

The LSTM module requires exactly the same 3D Tensor format as the RNN:
`(Batch_Size, Sequence_Length, Input_Features)`

Example: Predicting Tomorrow's Temperature based on the last 7 Days.
- Batch Size: 64 Cities.
- Sequence: 7 Days.
- Features: 1 (just temperature).
- Tensor: `(64, 7, 1)`.

---

## 3. The Twisted `forward()` Pass Outputs

When you push a tensor across `nn.LSTM()`, the C++ engine physically intercepts the 7 days, unrolls the timeloop, spins up the 3 Sigmoid Gates simultaneously per day, and dynamically tracks the additions to the Cell State.

Because there are two separate memories now, it spits them BOTH out!

```python
    def forward(self, x):
        
        # The LSTM spits out the comprehensive sequence output (lstm_out),
        # AND a specialized internal Tuple containing the two final memories!
        
        lstm_out, (final_hidden_state, final_cell_state) = self.lstm(x)
        
        # 'lstm_out' contains all 7 short-term memory outputs sequentially.
        # 'final_hidden_state' is exactly Day 7's short-term memory.
        # 'final_cell_state' is exactly Day 7's Long-Term Conveyor Belt!
        
        # We only care about predicting Tomorrow's temperature. Walk away from the conveyor belt!
        # Just grab the Final Hidden State (Short-Term prediction logic) and squeeze it!
        final_hidden_state = final_hidden_state.squeeze(0)
        
        # Push to the Dense Output Node
        prediction = self.output(final_hidden_state)
        
        return prediction
```

---

## 4. Why did we throw away the Cell State?

The `final_cell_state` variable was completely discarded inside the `forward()` pass. Why?
Because the entire purpose of the Cell State is purely internal architectural stabilization!

The Output Gate already filtered the Cell State and condensed it directly into the `final_hidden_state` specifically to interact with the Output Prediction Weights!

The Cell State's ONLY job is to carry information linearly forward to Day 8 to prevent the math from crashing. Because we are predicting outside the timeline entirely, it has fulfilled its purpose and is discarded computationally.

---

## Summary
- A PyTorch LSTM replaces `nn.RNN` with **`nn.LSTM()`**.
- The `nn.LSTM` command mathematically constructs the massive gated architecture in C++ internally and unrolls Time.
- The command explicitly returns a specialized Tuple output containing **(Hidden State, Cell State)**.
- The **Cell State** is internally vital for maintaining Long-Term gradients, but it is typically discarded during the final Output Prediction projection mapping layer, which relies securely on the localized context of the Final Hidden State!
