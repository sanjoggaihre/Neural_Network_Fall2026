# Cats vs Dogs Classifier

A convolutional neural network (CNN) that classifies images as cat or dog, improved step by step across seven notebooks.

## What the code does

All versions share the same base:

- 64x64 color images: 2,000 for training, 1,000 for validation and 1,000 for testing.
- Four convolution layers (32, 64, 128 and 256 filters) with ReLU and pooling, then one sigmoid output.
- Binary cross-entropy loss and the Adam optimizer (learning rate 0.001), set to train for 60 epochs.

## Why we did this

CNNs use the spatial structure of images, which fully connected networks ignore. Our first model reached 100% training accuracy but only about 76% on validation data, which is overfitting. The later notebooks add techniques to address this.

| Step | Notebook (`Classifier_CatsDogs-...`) | What we added | Why |
|---|---|---|---|
| 1 | `Template` | Baseline CNN | Starting point for comparison |
| 2 | `Visualization` | Plots of convolution outputs | See what the filters respond to |
| 3 | `Visualization-Scaling` | Normalization with ImageNet mean and standard deviation | Put input channels on a similar scale |
| 4 | `Visualization-Scaling-Dropout` | Dropout (0.2 after convolutions, 0.3 before the output) | Stop the network relying on a few features |
| 5 | `...-DataAug` | Random flips and rotations up to 10 degrees | Add variety to a small dataset |
| 6 | `...-with-regularization` | L2 penalty on the weights (L1 version included but commented out) | Discourage large weights |
| 7 | `...-with-regularization_and_batch_normalization` | Batch normalization after each convolution | Make training more stable |

## Results

Training and validation values are from the last completed epoch.

| Step | Training | Validation | Test |
|---|---|---|---|
| 1. Baseline | 100.0% | 75.8% | 76.4% |
| 2. Visualization | 100.0% | 77.1% | 76.8% |
| 3. Scaling | not run | not run | not run |
| 4. Dropout | 79.8% | 77.6% | 73.0% |
| 5. Data augmentation | 77.4% | 75.2% | 73.5% |
| 6. L2 regularization | 75.9% | 74.0% | 72.6% |
| 7. Batch normalization | 72.7% | 74.4% | not run (31 of 60 epochs shown) |

Dropout and the later steps greatly reduced the gap between training and validation accuracy, but they did not improve test accuracy in these runs. Training for longer or using less regularization would be worth trying.

## Limitations

- In steps 5 to 7, the random flips and rotations are also applied to validation and test images, so those scores can vary between runs. A separate transform without augmentation would fix this.
- In steps 4 to 6, the second visualization stops with an `IndexError`. Adding dropout shifted the layer positions, so the code reads the first convolution block instead of the second.

## Data

The images are not included. Set `data_dir` to a folder with `Train`, `Val` and `Test` subfolders, each containing `Cats` and `Dogs`. The notebooks use Windows-style paths and expect an NVIDIA GPU (`cuda:0`), so both may need changing on another computer.
