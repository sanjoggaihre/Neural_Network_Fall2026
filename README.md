# Neural Networks, Fall 2026

Course notebooks that build up from a single neuron to generative networks. The first three topics are written from scratch in NumPy, and the rest use PyTorch.

## Topics

| Folder | What it covers | Built with |
|---|---|---|
| [01_Perceptron](01_Perceptron/) | A single neuron that learns a line between two classes | NumPy |
| [02_Delta_Rule](02_Delta_Rule/) | A sigmoid neuron trained with gradient descent | NumPy |
| [03_Backpropagation](03_Backpropagation/) | A one-hidden-layer network that classifies 8x8 digits | NumPy, scikit-learn |
| [04_MNIST_Classification](04_MNIST_Classification/) | A deeper network for 28x28 handwritten digits | PyTorch |
| [05_CatsDogs_Classifier](05_CatsDogs_Classifier/) | A CNN for cat and dog images, with steps to reduce overfitting | PyTorch |
| [06_GAN](06_GAN/) | Two competing networks that generate digit images | PyTorch |
| [Project](Project/) | Course project: a CNN that classifies shapes, comparing architectures, optimizers and training set sizes | PyTorch |

Each folder has its own README explaining the code, the reasons behind it, the results and any unfinished parts.

## Folder structure

```
.
├── README.md
├── 01_Perceptron/
│   ├── README.md
│   └── PerceptronUsingHebbsLearning.ipynb
├── 02_Delta_Rule/
│   ├── README.md
│   └── DeltaRule.ipynb
├── 03_Backpropagation/
│   ├── README.md
│   └── BackProp.ipynb
├── 04_MNIST_Classification/
│   ├── README.md
│   └── MNIST_Classification_Torch.ipynb
├── 05_CatsDogs_Classifier/
│   ├── README.md
│   ├── Classifier_CatsDogs-basic.ipynb
│   ├── Classifier_CatsDogs-Visualization.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug-with-regularization.ipynb
│   └── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug-with-regularization_and_batch_normalization.ipynb
├── 06_GAN/
│   ├── README.md
│   ├── GAN_MNIST_Ver0.ipynb
│   ├── GAN_MNIST_Ver1.ipynb
│   └── GAN_MNIST_Ver2.ipynb
└── Project/
    ├── README.md
    ├── EE5410_Project_Report.pdf
    ├── Classifier_Shapes_Architecture_1.ipynb
    ├── Classifier_Shapes_Architecture_2.ipynb
    ├── Classifier_Shapes_Architecture_3.ipynb
    ├── Classifier_Shapes_Modification_1_1000_images.ipynb
    └── Classifier_Shapes_Modification_2_6000_images.ipynb
```

## Running the notebooks

Install the libraries:

```bash
pip install notebook numpy pandas matplotlib seaborn scikit-learn torch torchvision torchinfo
```

Then run `jupyter notebook` and open any notebook. The cats and dogs notebooks expect an NVIDIA GPU. The project notebooks were written for Google Colab with a GPU.

## Data

Large data files are not included in this repository.

| Topic | Data |
|---|---|
| 01, 02 | Defined inside the notebook |
| 03 | Included with scikit-learn |
| 04 | Downloaded automatically by the notebook |
| 05 | Cat and dog images, needed separately |
| 06 | `mnist_train.csv`, needed separately |
| Project | Shape images, needed separately |

For topics 05, 06 and the project, change the file path in the notebook to where you saved the data.
