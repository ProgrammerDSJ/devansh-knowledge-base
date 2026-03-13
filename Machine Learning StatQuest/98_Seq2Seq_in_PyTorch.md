# Seq2Seq in PyTorch

## Source Information
- **Title:** Seq2Seq in PyTorch
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch, Sequence Modeling, Encoder-Decoder classes

---

## Overview

Building a structural Seq2Seq model in PyTorch requires isolating the Encoder and Decoder tightly into entirely completely separate `nn.Module` classes, and then mathematically binding them together inside a structural monolithic third master class!

---

## 1. The Encoder Class

The Encoder physically lacks an `nn.Linear()` output layer. It mathematically cannot make predictions!

```python
class Encoder(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_size):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.lstm = nn.LSTM(embedding_dim, hidden_size, batch_first=True)
        
    def forward(self, x):
        embedded = self.embedding(x)
        
        # The Encoder reads the entire sentence.
        # It natively returns the full outputs AND the 2 Final Memory Context Vectors!
        outputs, (hidden_state, cell_state) = self.lstm(embedded)
        
        # We physically heavily throw 'outputs' in the garbage entirely! (We are gagged).
        # We explicitly return ONLY the hidden memory context!
        return hidden_state, cell_state
```

---

## 2. The Decoder Class

The Decoder contains the exact identical physical Architecture, but it actively explicitly predicts the span of 10,000 Spanish Output words!

```python
class Decoder(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_size):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        
        # Exact identical LSTM structure!
        self.lstm = nn.LSTM(embedding_dim, hidden_size, batch_first=True)
        
        # We explicitly structurally Add the Output Node!
        self.output = nn.Linear(hidden_size, vocab_size)
        
    def forward(self, input_word, hidden_state, cell_state):
        embedded = self.embedding(input_word)
        
        # We structurally force the LSTM to calculate the current Math specifically 
        # heavily utilizing the EXACT contextual Memory States passed structurally directly via the arguments!
        outputs, (new_hidden, new_cell) = self.lstm(embedded, (hidden_state, cell_state))
        
        # Calculate the Spanish Translation!
        prediction = self.output(outputs)
        
        # Return cleanly both the mathematical Prediction AND the explicitly updated Memory Arrays!
        return prediction, new_hidden, new_cell
```

---

## 3. The Seq2Seq Master Controller

We build a massive 3rd Class to control the loop natively!

```python
class Seq2Seq(nn.Module):
    def __init__(self, encoder, decoder):
        super().__init__()
        self.encoder = encoder
        self.decoder = decoder
        
    def forward(self, english_input, spanish_target, teacher_forcing_ratio=0.5):
        batch_size = english_input.shape[0]
        sp_len = spanish_target.shape[1]
        sp_vocab = self.decoder.output.out_features
        
        # Manually create a massive empty Zero-Matrix natively to hold all Decoder outputs!
        outputs = torch.zeros(batch_size, sp_len, sp_vocab).to(english_input.device)
        
        # 1. Run the Gagged Encoder entirely! Get the Memory!
        hidden, cell = self.encoder(english_input)
        
        # 2. Extract strictly the initial <SOS> Token from the target labels!
        decoder_input = spanish_target[:, 0].unsqueeze(1)
        
        # 3. Formally physically Unroll the Mathematical Loop!
        import random
        for t in range(1, sp_len):
            
            # Run the Decoder utilizing the English Memory!
            prediction, hidden, cell = self.decoder(decoder_input, hidden, cell)
            
            # Overwrite the empty Zero Matrix precisely with the accurate Output Percentages!
            outputs[:, t, :] = prediction.squeeze(1)
            
            # TEACHER FORCING MATHEMATICS!
            # Randomly 50% of the time, we aggressively mathematically force exactly the true Spanish label cleanly into the next Input to structurally stabilize the Gradient!
            # The other 50% we force the Decoder's own guess (ArgMax) natively into the Input!
            
            teacher_force = random.random() < teacher_forcing_ratio
            highest_probability_guess = prediction.argmax(dim=2)
            
            decoder_input = spanish_target[:, t].unsqueeze(1) if teacher_force else highest_probability_guess
            
        return outputs
```

---

## Summary
- PyTorch **Seq2Seq** utilizes entirely distinct specialized `nn.Module` objects intelligently representing structurally decoupled **Encoder** and **Decoder** math calculations.
- The **Encoder** aggressively deletes its output array natively and physically explicitly returns entirely just `(hidden_state, cell_state)`.
- The **Master `Seq2Seq` Module** physically constructs a chaotic `for t in range()` loop!
- The loop sequentially passes the output of the **Decoder** heavily physically dynamically deeply backwards cleanly onto itself structurally simultaneously natively incorporating randomized **Teacher Forcing**.
