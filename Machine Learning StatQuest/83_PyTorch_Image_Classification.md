# Neural Networks in PyTorch: Image Classification

## Source Information
- **Title:** Neural Networks in PyTorch: Image Classification
- **Type:** YouTube Video (StatQuest)
- **Presenter:** Josh Starmer
- **Topics:** Image Tensors, Flattening, Cross-Entropy Loss, Dataloaders

---

## Overview

Image classification in PyTorch requires loading image files into mathematical Tensors, completely flattening those `Width x Height` matrices into single 1D strings of pixels, passing them into the Neural Network, and optimizing the network using the `CrossEntropyLoss` function (instead of Mean Squared Error).

---

## 1. Preparing the Images (Dataloaders)

Deep Learning requires tens of thousands of images. You cannot physically load 50,000 `.jpg` files into your physical RAM all at once. The computer will crash.

PyTorch invents the **DataLoader** to solve this. It is an optimized memory-manager that sits on your hard drive, opens 32 images at a time (a Mini-Batch!), converts them to Tensors on the fly, passes them to the GPU, and immediately deletes them from RAM to grab 32 more!

```python
import torchvision.transforms as transforms
import torchvision.datasets as datasets
from torch.utils.data import DataLoader

# Create a Transformer that mathematically converts the picture to a Tensor!
my_transform = transforms.Compose([
    transforms.Resize((28,28)), # Force all images to be exactly 28x28 pixels
    transforms.ToTensor()       # Convert pixels to 0-1 floated numbers
])

# Point the DataLoader at the folder of JPEGs!
train_dataset = datasets.ImageFolder(root='images/train/', transform=my_transform)

# Tell the DataLoader to feed the GPU exactly 32 images at a time, randomly shuffled!
train_loader = DataLoader(dataset=train_dataset, batch_size=32, shuffle=True)
```

---

## 2. Flattening the Images

A 28x28 image is a 2D matrix of numbers. 
A standard Dense Neural Network (Linear layer) only accepts a 1D straight line of numbers as input!

We must take the beautiful 2D square image, cut the image into 28 horizontal strips, and physically tape all 28 strips end-to-end to create a single massive 784-pixel long noodle!

```python
class ImageNN(nn.Module):
    def __init__(self):
        super().__init__()
        
        # Input Layer: 784 nodes (28x28 pixels)
        # Hidden Layer 1: Condensed to 50 nodes
        self.hidden1 = nn.Linear(784, 50)
        
        # Hidden Layer 2: 50 nodes to 50 nodes
        self.hidden2 = nn.Linear(50, 50)
        
        # Output Layer: 50 nodes condensed to EXACTLY 3 Nodes (Cat, Dog, Bird)
        self.output = nn.Linear(50, 3)
```

Inside the `forward()` pass, we must forcefully flatten the Tensor:
```python
    def forward(self, x):
        
        # VITAL STEP: Flatten the 32 images from (32 x 28 x 28) into (32 x 784)!
        # The 'view()' command surgically reshapes matrix dimensions instantly
        x = x.view(x.shape[0], -1)
        
        x = F.relu(self.hidden1(x))
        x = F.relu(self.hidden2(x))
        x = self.output(x)
        return x
```

---

## 3. The Cross-Entropy Loss (Where is SoftMax?)

In the math videos, we explicitly proved that you MUST wrap those 3 Raw Output Scores inside the SoftMax probability function, and then feed those probabilities into the Cross-Entropy equation.

However, in PyTorch:
```python
# The PyTorch Function!
loss_fn = nn.CrossEntropyLoss()
```
**`nn.CrossEntropyLoss()` inherently physically contains the SoftMax function permanently baked inside it!**
If you manually apply `F.softmax()` inside your `forward()` pass, and then hand it to `CrossEntropyLoss()`, PyTorch will violently apply SoftMax *A SECOND TIME* to numbers that are already probabilities, completely ruining the math!

You must pass the **RAW, UNADULTERATED SCORES (Logits)** directly out of the `output` layer straight into the `CrossEntropyLoss()` module! PyTorch will instantly handle the complex math internally and massively optimize the Calculus derivative!

---

## 4. The Training Loop Update

The loop looks identical, but we add a second mini-loop to iterate over the DataLoader!

```python
optimizer = optim.Adam(model.parameters(), lr=0.001)

for epoch in range(10): # 10 full passes over the dataset
    
    # Loop over the 32-image batches!
    for images, labels in train_loader:
        
        # Optional: Teleport data to GPU if it exists!
        images = images.to('cuda')
        labels = labels.to('cuda')
        
        # Pytorch standard optimization steps:
        optimizer.zero_grad()
        predictions = model(images)
        loss = loss_fn(predictions, labels)
        loss.backward()
        optimizer.step()
```

---

## Summary
- Massive datasets require the **DataLoader** memory manager to prevent RAM crashes.
- Dense networks cannot process 2D images. The `x.view()` command physically flattens the image into a 1-Dimensional 784-pixel line!
- `nn.CrossEntropyLoss()` is the mandatory loss function for multi-class prediction.
- It **Natively Contains SoftMax**. Do not manually convert the output scores into probabilities inside your model class! Pass the raw scores! Node outputs -> Loss Function!
