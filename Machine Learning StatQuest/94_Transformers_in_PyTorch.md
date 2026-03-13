# Transformers in PyTorch from Scratch

## Source Information
- **Title:** Transformers in PyTorch from Scratch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, `nn.TransformerEncoder`, MultiHead Attention

---

## Overview

You could theoretically manually matrix-multiply Q, K, and V tensors and execute your own custom SoftMax function in python. Or, you could just let PyTorch instantiate the entire billion-parameter Transformer architecture instantly.

---

## 1. Setting up the Positional Encodings

Since PyTorch doesn't natively come with a "Sine Wave Generator layer", we typically write a custom generic Class block holding the exact Sin/Cos mathematical formulas derived from the original `Attention Is All You Need` Google paper.

```python
import torch
import torch.nn as nn
import math

class PositionalEncoding(nn.Module):
    def __init__(self, d_model: int, dropout: float = 0.1, max_len: int = 5000):
        super().__init__()
        self.dropout = nn.Dropout(p=dropout)

        position = torch.arange(max_len).unsqueeze(1)
        div_term = torch.exp(torch.arange(0, d_model, 2) * (-math.log(10000.0) / d_model))
        pe = torch.zeros(max_len, 1, d_model)
        pe[:, 0, 0::2] = torch.sin(position * div_term)
        pe[:, 0, 1::2] = torch.cos(position * div_term)
        self.register_buffer('pe', pe)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Simply add the Sine wave perfectly aligned with the sequence length!
        x = x + self.pe[:x.size(0)]
        return self.dropout(x)
```

---

## 2. Defining the Transformer Architecture

```python
class MyTransformer(nn.Module):
    def __init__(self, vocab_size, embedding_dim=300):
        super().__init__()
        
        # 1. Coordinate Matrix!
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        
        # 2. Sine Wave Injector!
        self.pos_encoder = PositionalEncoding(d_model=embedding_dim)
        
        # 3. The Big Boy. Building the Transformer!
        # nhead=8: We want 8 separate "Attention Math Brains" evaluating the sentence 
        # simultaneously from 8 different perspectives! (Multi-Head Attention).
        # num_layers=6: The original ChatGPT architectural stack depth!
        encoder_layers = nn.TransformerEncoderLayer(d_model=embedding_dim, nhead=8)
        self.transformer_encoder = nn.TransformerEncoder(encoder_layers, num_layers=6)
        
        # 4. Final Classification output Node!
        self.output = nn.Linear(embedding_dim, 1)

```

---

## 3. The `forward()` Pass (Attention Processing)

```python
    def forward(self, src):
        
        # 1. Grab coordinates
        src = self.embedding(src)
        
        # 2. Inject Sine/Cosine frequencies
        src = self.pos_encoder(src)
        
        # 3. Smash the entire batch into the Transformer simultaneously!
        # This one function executes millions of Q/K/V Dot Products instantly implicitly natively in C++!
        transformer_out = self.transformer_encoder(src)
        
        # 4. Final output classification (Requires mapping the massive attention tensor back down)
        # Typically taking the mean of the sequence length axis
        final_pooled_context = transformer_out.mean(dim=0)
        
        prediction = self.output(final_pooled_context)
        
        return prediction
```

---

## 4. Why does this rule the world?

Because the entire architecture contains precisely zero `for` loops or sequential temporal dependencies (unlike LSTMs), PyTorch instantly offloads every single tensor matrix multiplication parallelly across `10,000` concurrent GPU processor cores! 
A Transformer can process a 5,000-word essay grammatically flawlessly in the exact same physical time it takes an LSTM to process a 50-word paragraph!

---

## Summary
- A standard Transformer architecture combines an `nn.Embedding` layer with a handwritten **Positional Encoding** layer.
- **`nn.TransformerEncoderLayer`** executes the massive Q/K/V multi-headed attention mechanism mathematically efficiently on GPU.
- **`nn.TransformerEncoder`** sequentially stacks 6 or 12 or 96 of those layers vertically!
- Due to the total lack of sequential constraints, training scales boundlessly parallelly perfectly on modern hardware!
