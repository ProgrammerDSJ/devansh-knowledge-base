# PyTorch: Lightning!

## Source Information
- **Title:** PyTorch: Lightning!
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** PyTorch Lightning framework, Boilerplate Code, Trainer

---

## Overview

Writing the exact same PyTorch Training Loop manually hundreds of times (`zero_grad()`, `backward()`, `step()`) is incredibly tedious and prone to human typos. Moving Tensors physically to the `cuda` GPU manually is error-prone. Attempting to write manual code to span the training model perfectly across 8 different interconnected GPUs in a server rack is an architectural nightmare.

**PyTorch Lightning** is an external wrapper library that instantly solves all of this by deleting the training loop entirely!

---

## 1. Upgrading the Module

Instead of creating a Class that inherits from `nn.Module`, we inherit from `pl.LightningModule`.

```python
import pytorch_lightning as pl

class LightningNN(pl.LightningModule):
    def __init__(self):
        super().__init__()
        self.hidden = nn.Linear(1, 10)
        self.output = nn.Linear(10, 1)
        self.loss_fn = nn.MSELoss()
        
    def forward(self, x):
        x = F.relu(self.hidden(x))
        x = self.output(x)
        return x
```

This looks identical! The only difference is what happens next.

---

## 2. Deleting the Loop (The Training Step)

Instead of writing a massive nested `for` loop outside the class, we simply define exactly how one single "Step" of training mathematically behaves inside the Class itself!

```python
    # Lightning natively knows how to pull the batch out of the dataloader!
    def training_step(self, batch, batch_idx):
        x, y = batch
        
        # 1. Forward Pass
        predictions = self.forward(x)
        
        # 2. Calculate Loss
        loss = self.loss_fn(predictions, y)
        
        # 3. Log the loss so we can see it on a graph later!
        self.log('train_loss', loss)
        
        # 4. Return the loss to the invisible engine!
        return loss
```

Wait! Where is `zero_grad()`? Where is `backward()`? Where is `step()`?
**Lightning handles all of the Calculus implicitly beneath the surface!**
If you simply `return` the calculated Loss Error, the Lightning Engine intercepts it, calls Autograd, and steps the optimizers automatically!

---

## 3. The Optimizer Setup

Because we deleted the external loop, we also deleted the external Optimizer instantiation. 
We simply define the optimizer as a function inside the Class!

```python
    def configure_optimizers(self):
        # We tell Lightning exactly which optimizer to use on ourselves
        optimizer = torch.optim.Adam(self.parameters(), lr=0.01)
        return optimizer
```

---

## 4. The Trainer (Unleashing the Engine)

Now, the entire model, the training step, the loss function, and the optimizers are all perfectly encapsulated inside a single, modular Python Class object. The code is beautifully clean.

To actually run the training, we just hand the Class to the **Lightning Trainer**!

```python
# Initialize our self-contained model
model = LightningNN()

# The Trainer is the Engine!
# We can tell it to use 4 Physical GPUs simultaneously with 1 line of code!
# We don't have to manually write ANY complicated CUDA memory distribution scripts!
trainer = pl.Trainer(
    max_epochs=10, 
    gpus=4, # Automatically detect and distribute math across 4 physical graphics cards!
    precision=16 # Automatically use 16-bit Float math to massively accelerate memory speeds!
)

# Start the Engine!
trainer.fit(model, train_dataloader=my_dataloader)
```

---

## Summary
- **PyTorch Lightning** wraps standard PyTorch code to eliminate manual boilerplate `for` loops.
- You define the `training_step()` method, specifying how exactly 1 batch of data should be converted into an Error Loss.
- You solely explicitly `return loss`. Lightning automatically executes `backward()` and `optimizer.step()` invisibly.
- The `pl.Trainer` object can effortlessly distribute your simple code across massive clusters of GPUs simultaneously, handling all complex hardware distribution mechanics implicitly!
