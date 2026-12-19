# Course Project: CNN Shape Classification

A convolutional neural network (CNN) that classifies images as circles, squares, stars or triangles. The project compares architectures and optimizers, then tests how well the best setup works with fewer training images.

**Full report:** [EE5410_Project_Report.pdf](EE5410_Project_Report.pdf)

## What the code does

The data has 11,904 training, 1,492 validation and 1,484 test images, with the same number per class in each split. Images are loaded as one grayscale channel and resized from 200x200 to 150x150.

| Notebook | Purpose |
|---|---|
| `Classifier_Shapes_Architecture_1.ipynb` | Train Architecture 1 with five optimizers |
| `Classifier_Shapes_Architecture_2.ipynb` | Train Architecture 2 with five optimizers |
| `Classifier_Shapes_Architecture_3.ipynb` | Train Architecture 3 with five optimizers |
| `Classifier_Shapes_Modification_1_1000_images.ipynb` | Retrain the best setup on 1,000 images, with and without changes |
| `Classifier_Shapes_Modification_2_6000_images.ipynb` | Retrain the best setup on 6,000 images, with and without changes |

Every model has one 3x3 convolution, ReLU, max pooling, one hidden layer and four outputs. All runs use cross-entropy loss, 20 epochs and a batch size of 32.

| Architecture | Filters | Max pool | Hidden units | Parameters |
|---|---|---|---|---|
| 1 | 16 | 4x4 | 12 | 263,072 |
| 2 | 4 | 2x2 | 4 | 90,064 |
| 3 | 32 | 4x4 | 16 | 701,332 |

## Why we did this

- **Compare architectures and optimizers:** the same network can learn well with one optimizer and fail with another, so we tested all 15 combinations.
- **Use one grayscale channel:** the red, green and blue channels were identical, so three channels would add weights but no information.
- **Train on fewer images:** labeled data is often limited. We tested whether augmentation and regularization help when there is less of it.

## Results

### Architectures and optimizers

Test accuracy after 20 epochs, with a learning rate of 0.001:

| Optimizer | Architecture 1 | Architecture 2 | Architecture 3 |
|---|---|---|---|
| SGD | 98.05% | 50.94% | 98.05% |
| SGD with momentum | 97.98% | 75.07% | 98.05% |
| Adam | 97.64% | 25.00% | 73.11% |
| RMSprop | 25.00% | 98.11% | **98.18%** |
| NAdam | 25.00% | 25.00% | 98.38% |

With four balanced classes, 25% is the same as guessing. We chose **Architecture 3 with RMSprop** because it had 100% validation accuracy and the lowest validation loss. NAdam scored slightly higher on the test set, but test results were not used to choose the model.

### Fewer training images

The modified runs add random flips and rotations, batch normalization, dropout and an L2 penalty. Both runs use a learning rate of 0.0001, because the 1,000-image model did not learn at 0.001.

| Training images | Baseline test accuracy | Modified test accuracy |
|---|---|---|
| 1,000 | 97.91% | 98.52% |
| 6,000 | 98.05% | **99.19%** |

The changes improved test accuracy for both sizes. They were applied together, so these results do not show how much each one helped.

## Running the notebooks

The notebooks were written for Google Colab with a GPU. They mount Google Drive and read images from `/content/shapes`, which needs `Train`, `Val` and `Test` folders, each with `circle`, `square`, `star` and `triangle` subfolders.

The images are not included. To run elsewhere, skip the Google Drive cells and change `data_dir`.
