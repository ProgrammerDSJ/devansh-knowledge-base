# StatQuest: Word2Vec in PyTorch

## Source Information
- **Title:** StatQuest: Word2Vec in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, Skip-Gram, Word2Vec Implementation

---

## Overview

This video demonstrates exactly how to code the ridiculous "Skip-Gram Fake Task" in PyTorch to train an Embedding Matrix so that we can rip it out and use it identically across entirely different machine learning projects!

---

## 1. Preparing the Fake Target Data

You have a sentence: `"The quick brown fox jumps"`

We MUST format this data into Input/Output pairs for the PyTorch DataLoader! We use a **Context Window**.
If the Context Window is `size = 2` (2 neighbors ahead, 2 neighbors behind):

- **Target Word:** `brown`
- **Neighbor 1:** `The`
- **Neighbor 2:** `quick`
- **Neighbor 3:** `fox`
- **Neighbor 4:** `jumps`

Dataset Pairs for PyTorch:
- `(brown, The)`
- `(brown, quick)`
- `(brown, fox)`
- `(brown, jumps)`

---

## 2. Building the Dumb Network

We build an astonishingly stupid 2-layer network with absolutely no Activation Functions.

```python
class Word2VecModel(nn.Module):
    def __init__(self, vocab_size, embedding_dim=300):
        super().__init__()
        
        # Layer 1: The magical Coordinate Matrix we actually want to train!
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        
        # Layer 2: The mathematically enforced Decipher projection
        # This takes the 300 Coordinates, and expands them back into thousands of Raw Classification Scores! 
        # (1 score for every word in the dictionary!)
        self.output = nn.Linear(embedding_dim, vocab_size, bias=False)
        
    def forward(self, input_word_id):
        # 1. Grab the 300 Random Coordinates
        coords = self.embedding(input_word_id)
        
        # 2. Expand them out to 10,000 Prediction Scores
        # DO NOT WRAP THIS IN RELU! We need the pure linear transformations!
        raw_scores = self.output(coords)
        
        return raw_scores
```

---

## 3. Training and Extracting the Magic

The Training Loop looks completely identical to generic Multi-Class Image classification.
- We aggressively feed it Millions of `(brown, fox)` pairs.
- We calculate the error using the `nn.CrossEntropyLoss()` function (which handles the terrifying SoftMax math natively!).
- We `loss.backward()`.
- The coordinates shift geography!

```python
import torch.optim as optim

optimizer = optim.Adam(model.parameters(), lr=0.01)

for epoch in range(100):
    for input_word, target_neighbor in dataloader:
        optimizer.zero_grad()
        predictions = model(input_word)
        loss = loss_fn(predictions, target_neighbor)
        loss.backward()
        optimizer.step()
```

### The Best Part! (Discarding the Math)
Once the training completely finishes running across the entire 10,000-word dataset, we physically hack open the model class and delete the output layer entirely! We extract the trained Embedding Matrix and save it to our hard drive.

```python
# EXPORT THE EMBEDDING MATRIX FOREVER!
trained_embeddings = model.embedding.weight.data

torch.save(trained_embeddings, 'my_custom_word2vec.pt')
```

Now, anytime we build a completely separate, new Neural Network predicting whether an Email is Spam or Not Spam, we just load `my_custom_word2vec.pt` directly into that new network's `self.embedding = nn.Embedding.from_pretrained(trained_embeddings)`! 

It starts the new math equation with perfectly trained geographical NLP locations out of the box!

---

## Summary
- Break sentences strictly into **`Target_Word -> Neighbor_Word`** pairs using a Context Window.
- Build a bare-bones linear Network with an `nn.Embedding` layer scaling to the Output Vocabulary.
- Train it relentlessly using `CrossEntropyLoss()` on millions of paired rows.
- Extract `model.embedding.weight.data` and save it to disk! The heavy math is permanently baked into the geometry!
