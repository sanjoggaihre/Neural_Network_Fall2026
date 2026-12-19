# Backpropagation

A neural network with one hidden layer, written from scratch in NumPy, that classifies handwritten digits.

**Notebook:** `BackPropTemplate.ipynb`

## What the code does

- Loads the scikit-learn digits dataset: 1,797 images of 8x8 pixels.
- Scales pixels to the range 0 to 1, splits the data 80/20, and one-hot encodes the labels.
- Builds a network with 64 inputs, 32 sigmoid hidden units and 10 softmax outputs.
- Implements the forward pass, cross-entropy loss, backward pass and weight updates by hand.
- Trains for 15,000 full-batch epochs with a learning rate of 0.1.
- Plots the losses and looks at the misclassified images.

## Why we did this

A single neuron can only draw a straight boundary. A hidden layer lets the network learn more complex patterns, and backpropagation tells us how much each hidden weight contributed to the error. Writing the gradients ourselves shows what PyTorch later does automatically.

## Design choices

- **Xavier-style initialization** keeps early activations in a range where the sigmoid can learn.
- **Softmax with cross-entropy** suits a problem with ten classes.
- **Subtracting the maximum before the exponential** prevents numerical overflow in softmax.

## Result

| Data | Accuracy |
|---|---|
| Training | 99.8% |
| Test | 97.2% (10 of 360 images wrong) |

The test set is also used to track validation loss during training.
