# StatQuest: Word Embeddings in PyTorch

## Source Information
- **Title:** StatQuest: Word Embeddings in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, `nn.Embedding`, NLP

---

## Overview

Loading raw text words into a PyTorch Neural Network requires mapping integer IDs directly to an internal 300D Coordinate Matrix. PyTorch provides a native layer to hold this massive coordinate system: **`nn.Embedding`**.

---

## 1. Preparing the Text (Vocabulary IDs)

PyTorch cannot mathematically process alphabet strings ("Apple"). The `nn.Embedding` matrix refuses to accept letters.

Before feeding Data into PyTorch, you must manually build a Python Dictionary mapping every unique English word in your dataset to a unique arbitrary Integer ID.
- "The" = `0`
- "apple" = `1`
- "chased" = `2`
- "dog" = `3`

Your Input Tensor must simply be a list of these numerical integers:
`Input_Sentence = [0, 1, 2, 0, 3]`

---

## 2. Defining the Embedding Layer

```python
import torch
import torch.nn as nn

class MyNLP(nn.Module):
    def __init__(self):
        super().__init__()
        
        # Define the Embedding Matrix Layer
        # num_embeddings = 10,000 (The total number of unique words in your Python vocabulary dictionary)
        # embedding_dim = 300 (The number of X/Y spatial axes you want to plot the words on. Usually 300)
        self.embedding = nn.Embedding(num_embeddings=10000, embedding_dim=300)
        
        # A standard Linear classification output layer
        self.output = nn.Linear(300, 1)
```

**What does `nn.Embedding(10000, 300)` actually do?**
When you instantiate the class, PyTorch internally generates a massive Spreadsheet with 10,000 Rows and 300 Columns. It fills every single intersecting box with completely random, arbitrary numbers (Weights).

It has physically created 300-Dimensional Spatial Coordinates for all 10,000 words!

---

## 3. The `forward()` Pass

```python
    def forward(self, word_id_tensor):
        
        # You feed the simple Integer [3] ('dog') into the Embedding Layer.
        word_coodinates = self.embedding(word_id_tensor)
        
        # PyTorch literally just treats the [3] as a Row-Index ID!
        # It instantaneously jumps down to Row 3 of the massive internal matrix, 
        # grabs the 300 Random Coordinate numbers stored there, and hands them back to you!
        
        # Now you push those 300 spatial coordinates through the rest of the Dense equations!
        prediction = self.output(word_coodinates)
        
        return prediction
```

---

## 4. Training the Embeddings

Because the `nn.Embedding` matrix is technically a PyTorch NN block, the 3 Million arbitrary numbers filling the matrix are natively registered as `.parameters()` inside the PyTorch computational graph!

When you run your PyTorch Training Loop (`loss.backward()` and `step()`), the calculus derivatives automatically ripple completely backwards down the network, crash firmly into the literal `nn.Embedding` matrix, **and explicitly modify the Coordinate Weights!**

PyTorch naturally geographically drags the spatial coordinates around the 300-Dimensional space during standard Backpropagation!

---

## Summary
- Convert strings into **Integer IDs** using a generic Python vocabulary dictionary.
- Create an **`nn.Embedding(vocab_size, dims)`** layer. It acts exactly like a giant Python dictionary mapping an Integer ID to an array of 300 tunable Weights.
- During `loss.backward()`, PyTorch seamlessly optimizes those arbitrary coordinates inside the Embedding layer!
