# Delta Rule

A single sigmoid neuron trained with gradient descent, written from scratch in NumPy.

**Notebook:** `DeltaRuleTemplate.ipynb`

## What the code does

- Scales eight 2D points to the range 0 to 1 and adds a bias input.
- Computes a sigmoid output and the squared error, `0.5 * (target - output)^2`.
- Updates the weights after every point by following the error gradient, with a learning rate of 0.05.
- Stops when the epoch error falls below 0.01, or after 1000 epochs.
- Plots the error and predicts outputs for five new points.

## Why we did this

The perceptron's step function has no useful gradient. Replacing it with a sigmoid makes the error differentiable, so we can use gradient descent. The same idea is extended to multiple layers in backpropagation.

We scale the inputs because large values push the sigmoid into its flat regions, where gradients are close to zero and learning is slow.

## Result

The saved run used all 1000 epochs and ended with an error of about 0.131, so it did not reach the 0.01 target. The starting weights are random, so results vary.

## Limitations

The weights are learned on scaled data, but the decision boundary is drawn over the original, unscaled points. The plotted line is therefore not the exact learned boundary. Plotting the scaled points would fix this.
