# PyTorch for Beginners

## Source Information
- **Title:** PyTorch for Beginners
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Training Loops, Optimizers, Loss Calculus

---

## Overview

We know how to build a basic Neural Network structure in PyTorch. But how do we actually unleash Gradient Descent on it to find the perfect weights? 

Because of PyTorch's dynamic nature, there is no generic `.fit(X, y)` button like in `scikit-learn`. We must manually write the **Training Loop** step by step.

---

## 1. Setting up the Optimization Engine

Before starting the loop, we must explicitly declare our Loss Function, and instantiate our specific Optimizer.

```python
import torch.optim as optim

# Because we are predicting continuous Drug Dosage, we use Mean Squared Error (MSE) Loss!
loss_fn = nn.MSELoss()

# We instantiate the Stochastic Gradient Descent (SGD) optimizer.
# We physically hand the optimizer ALL the nested random weights/biases buried in the model!
# We also set the Learning Rate to 0.01!
optimizer = optim.SGD(model.parameters(), lr=0.01)
```

---

## 2. The Great Training Loop

To train the network, we build a heavy literal `for` loop mimicking the conceptual Backpropagation steps perfectly mathematically.

```python
epochs = 100  # Number of times to loop over the dataset

for epoch in range(epochs):
    
    # ZERO OUT ALL PREVIOUS GRADIENTS!
    # (PyTorch aggressively hoards and adds all gradients together permanently to save memory. 
    # If we don't wipe the memory banks to 0 at the start of a new loop, the calculation explodes!)
    optimizer.zero_grad()
    
    # 1. FORWARD PASS: Shove the training data through the random network Weights
    predicted_dosage = model(input_data)
    
    # 2. CALCULATE ERROR: Compare the Prediction against the Truth
    loss = loss_fn(predicted_dosage, actual_dosage)
    
    # 3. BACKPROPAGATION: Perform the Calculus Chain Rule backwards through every single node!
    # (This one tiny line of code magically calculates partial derivatives for millions of tensors instantly!)
    loss.backward()
    
    # 4. OPTIMIZE (Downward Step!): Tell the Optimizer to subtract the Gradients * Learning Rate
    optimizer.step()
    
    # Print the crashing error!
    print(f'Epoch {epoch}: Loss {loss.item()}')
```

---

## 3. The Power of `loss.backward()` (Autograd)

How does `loss.backward()` execute complex Calculus derivatives across thousands of user-defined nested arbitrary math equations?

PyTorch utilizes a silent, invisible tracker called **Autograd**. 
Every single time you mutate or multiply a Tensor in PyTorch, the Autograd system quietly attaches a "Tracker Node" tracing perfectly where the Tensor mathematically came from (literally saving the function used). 

When you call `backward()`, the engine simply turns around and walks backwards down that aggressively tracked memory trail, mathematically reversing every single saved function using standard Calculus Chain Rules! It requires no hardcoding!

---

## 4. Predicting New Data

Once the 100-loop cycle finishes stepping down the Loss curve, the `model.parameters()` are permanently permanently updated to their optimal locations.

We must wrap our new predictions in `torch.no_grad()` to temporarily shut off the Autograd engine. We aren't calculating derivatives anymore! Shutting it off frees up massive amounts of RAM and vastly accelerates the final prediction speed.

```python
# Pass a new Mystery Mouse (Input value = 14.5) through the final trained model!
new_mouse = torch.tensor([14.5])

with torch.no_grad():
    final_prediction = model(new_mouse)
    
print(f"Predicted Drug Dosage: {final_prediction.item()}")
```

---

## Summary
- Because PyTorch is entirely explicitly programmed manually, you cannot simply `fit()` the model.
- You must write the actual sequential **Training Loop**.
- **`optimizer.zero_grad()`:** Wipes the accumulated calculus memory banks.
- **`loss = loss_fn(pred, truth)`:** Calculates the Sum of Squared Residuals.
- **`loss.backward()`:** Invokes the Autograd engine to generate the perfect backwards calculus derivatives!
- **`optimizer.step()`:** Physically updates the `Weight` and `Bias` tensors downward!
- Use **`torch.no_grad()`** to safely lock the model during regular use.
