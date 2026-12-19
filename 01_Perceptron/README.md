# Perceptron

A single neuron with a binary (step) activation, written from scratch in NumPy.

**Notebook:** `PerceptronUsingHebbsLearning.ipynb`

## What the code does

- Defines eight 2D points in two classes, with a bias input of 1 added to each.
- Starts from random integer weights and updates them after every point: `W = W + lr * (target - predicted) * x`, with a learning rate of 0.2.
- Stops when an epoch has zero errors, or after 50 epochs.
- Plots the error per epoch and the decision boundary after each epoch.

The notebook calls this Hebb's training rule. Because the update depends on the error, it is the form usually known as the perceptron learning rule.

## Why we did this

The perceptron is the simplest trainable neural network. Building it by hand shows how weights and bias define a line between two classes, and how learning from mistakes moves that line.

## Result

In the saved run, training reached zero errors after 20 epochs. The starting weights are random, so this number changes between runs.

## Limitations

- A single perceptron can only separate classes that a straight line can divide.
- Test points are defined, but the cell that would classify and plot them is still empty.
