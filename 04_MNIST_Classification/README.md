# MNIST Classification with PyTorch

A fully connected network that classifies 28x28 handwritten digits.

**Notebook:** `MNIST_Classification_Torch_Temp.ipynb`

## What the code does

- Downloads MNIST with torchvision and normalizes the images.
- Splits the 60,000 training images into 50,000 for training and 10,000 for validation.
- Builds a network with layers 784 -> 256 -> 128 -> 10, using ReLU in the hidden layers.
- Trains for 10 epochs with SGD (learning rate 0.001, batch size 32), on a GPU if one is available.
- Plots training and validation loss.

## Why we did this

After writing backpropagation by hand, we move to PyTorch, which computes gradients automatically. This makes it practical to train a deeper network on a much larger dataset, using mini-batches and a GPU.

## Result

| Epoch | Training loss | Validation loss |
|---|---|---|
| 1 | 0.876 | 0.972 |
| 10 | 0.181 | 0.260 |

Each value is the loss of the last batch in that epoch, not an average over the epoch.

## Still to do

The inference, accuracy and confusion matrix cells are unfinished, so there is no accuracy result yet.

## Data

The notebook downloads MNIST automatically into a `data` folder.
