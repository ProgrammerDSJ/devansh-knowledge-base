# Attention in PyTorch

## Source Information
- **Title:** Attention in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, `nn.MultiheadAttention`, Sequence Alignment

---

## Overview

We know how generic Attention forces the Decoder to mathematically analyze all the Outputs of the Encoder.
How do we actually code that complex Dot-Product math in PyTorch?

Instead of manually writing nested `for-loops` to execute dot products and SoftMax percentages, PyTorch provides the incredibly optimized `nn.MultiheadAttention` module.

---

## 1. Defining the Attention Layer

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DecoderWithAttention(nn.Module):
    def __init__(self, hidden_dim=16):
        super().__init__()
        
        # The Decoder has its own internal LSTM!
        self.lstm = nn.LSTM(input_size=16, hidden_size=16, batch_first=True)
        
        # We explicitly add the MultiheadAttention block!
        # embed_dim=16 (The size of the Memory Vectors being passed around)
        # num_heads=1 (For generic simple Attention, we just use 1 head)
        self.attention = nn.MultiheadAttention(embed_dim=16, num_heads=1, batch_first=True)
        
        # The Final Output Layer (Translating back into 10,000 Spanish Words)
        self.output = nn.Linear(16, 10000)
```

---

## 2. Passing the Keys, Queries, and Values

When utilizing generic Attention between an Encoder and a Decoder, the Query, Key, and Value tensors come from completely different physical locations!

- **Query:** Comes actively from the `Decoder` (What Spanish word am I trying to translate right now?).
- **Key:** Comes totally from the `Encoder` (What are all the complete English memories?).
- **Value:** Comes totally from the `Encoder` (The exact same English memories!).

```python
    def forward(self, decoder_current_state, encoder_all_outputs):
        
        # The Attention mechanism takes THREE separate inputs!
        # Query = Decoder's current struggling memory state.
        # Key = The massive array of all 50 English hidden state outputs!
        # Value = The exact same massive array of all 50 English hidden states!
        
        # It calculates the Dot Product between the Query and the Keys!
        # It runs SoftMax!
        # It multiplies those percentages perfectly against the Values!
        # It spits out the EXACT contextual English meaning required to translate!
        
        context_vector, attention_weights = self.attention(
            query = decoder_current_state,
            key = encoder_all_outputs,
            value = encoder_all_outputs
        )
        
        # Add the context vector into the LSTM output and get the Spanish Word!
        prediction = self.output(context_vector)
        
        return prediction
```

---

## 3. The Multi-Head Secret

Why does the function say `MultiheadAttention` if we only used 1 Head?

Because PyTorch intentionally built the function identically for both generic Sequence-to-Sequence Attention *and* cutting-edge Transformer Self-Attention!

If you change `num_heads=8`, PyTorch instantly mathematically slices the 16-Dimensional Memory Vector into 8 totally completely mathematically independent 2-Dimensional vectors! 

It runs the exact Dot Product Attention equation across 8 totally different isolated GPU math cores concurrently!
- Head 1 perfectly learns to track "Noun -> Adjective" relationships.
- Head 2 perfectly learns to track "Subject -> Verb" relationships.

By physically isolating the math into multi-headed quadrants, the Neural Network optimizes dramatically faster and learns vastly more complex grammatical nuance!

---

## Summary
- PyTorch provides the natively optimized **`nn.MultiheadAttention`** layer.
- `Q`, `K`, and `V` must be explicitly passed to the layer simultaneously.
- In Seq2Seq, the `Query` comes entirely from the Decoder. The `Key` and `Value` are physically identically the exact outputs of the Encoder!
- **Multi-Headed** mathematical slicing forces the network to specialize in learning nuanced, multifaceted grammatical rules simultaneously.
