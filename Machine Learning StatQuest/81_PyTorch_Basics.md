# Neural Networks in PyTorch: The Basics

## Source Information
- **Title:** Neural Networks in PyTorch: The Basics
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Python, PyTorch, Deep Learning, Tensors

---

## Overview

**PyTorch** is an incredibly powerful, widely used Deep Learning framework in Python developed by Meta. It allows you to build massive Neural Networks and perform automated Backpropagation (Autograd) instantaneously without writing any calculus by hand.

---

## 1. Tensors vs Numpy Arrays

The fundamental building block of PyTorch is the **Tensor**.
A Tensor is mathematically identical to a NumPy Array (a grid of numbers: 1D vectors, 2D matrices, 3D cubes, etc.).

Why invent an entirely new data structure?
Because standard NumPy arrays live on the computer's CPU RAM.
**Tensors** are purposefully designed to be instantly teleported directly into the **VRAM of a GPU (Graphics Card)**. GPUs are built to multiply millions of matrices simultaneously for video games, which makes them astronomically faster at calculating Deep Learning math than CPUs!

```python
import torch

# Create a simple 1D Tensor
input_tensor = torch.tensor([12.0, 110.0, 45.0])
```

---

## 2. Building a Basic Neural Network

Building a network in PyTorch requires creating a Python `Class` that inherits from `torch.nn.Module`.

You must define two mandatory functions:
1. `__init__()`: Initializes the physical structure of the hidden nodes/layers.
2. `forward()`: Mathematically passes the `input_tensor` across the layers.

### Step 1: Initialize the Structure
```python
import torch.nn as nn
import torch.nn.functional as F

class SimpleNN(nn.Module):
    def __init__(self):
        super().__init__()
        
        # Define a Fully Connected (Linear) Hidden Layer
        # Input has 1 feature, Output creates 2 hidden nodes!
        self.hidden1 = nn.Linear(1, 2)
        
        # Define the Final Output Layer
        # It takes the 2 hidden nodes, and condenses them into 1 Prediction Number!
        self.output = nn.Linear(2, 1)
```

### Step 2: Push the Math Forward
By default, the `nn.Linear()` function only calculates `(Weight * X) + Bias`. It just draws straight lines.
To bend the lines, we must manually pass the straight lines through an Activation Function (like ReLU) inside the `forward()` pass!

```python
    def forward(self, x):
        # Pass input 'x' through the first hidden layer weights
        x = self.hidden1(x)
        
        # Bend the math by shoving it into ReLU
        x = F.relu(x)
        
        # Pass the bent math through the final Output Weights and Bias
        x = self.output(x)
        
        return x
```

---

## 3. Initializing Random Weights

When you instantiate the class `model = SimpleNN()`, PyTorch completely randomly generates all the hidden Weights and Biases internally.

If we want the training to be entirely reproducible, we must brutally hard-code a magical seed parameter before building the network.

```python
# Force reproducibility
torch.manual_seed(42)

# Build the model!
model = SimpleNN()

# Print the randomized starting weights!
print(model.hidden1.weight)
print(model.hidden1.bias)
```

---

## 4. Why use PyTorch over Keras/TensorFlow?

TensorFlow 1.0 required building static, unchangeable, terrifyingly complex computation graphs before running any data through them. 
**PyTorch utilizes Dynamic Computation Graphs.** The network mathematically builds itself on the fly *as the Python code executes line-by-line*.

If you want to use a standard Python `if/else` statement inside the `forward()` pass to randomly skip Layer 2 depending on the data, PyTorch handles it flawlessly! This massive flexibility made PyTorch the undisputed champion of the research and production Deep Learning ecosystem.

---

## Summary
- **Tensors** are NumPy matrices optimized to run natively on GPU hardware.
- A basic PyTorch Neural Network is a **Class derived from `nn.Module`**.
- `__init__()` builds the physical layers using `nn.Linear()`.
- `forward(x)` actually plugs the data into the layers and bends it using `F.relu()`.
- The network randomly initializes its weights inherently upon creation.
