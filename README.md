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
│   └── DeltaRuleTemplate.ipynb
├── 03_Backpropagation/
│   ├── README.md
│   └── BackPropTemplate.ipynb
├── 04_MNIST_Classification/
│   ├── README.md
│   └── MNIST_Classification_Torch_Temp.ipynb
├── 05_CatsDogs_Classifier/
│   ├── README.md
│   ├── Classifier_CatsDogs-Template.ipynb
│   ├── Classifier_CatsDogs-Visualization.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug.ipynb
│   ├── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug-with-regularization.ipynb
│   └── Classifier_CatsDogs-Visualization-Scaling-Dropout-DataAug-with-regularization_and_batch_normalization.ipynb
└── 06_GAN/
    ├── README.md
    ├── GAN_MNIST_Ver0-Template.ipynb
    ├── GAN_MNIST_Ver1-Template.ipynb
    └── GAN_MNIST_Ver2-Template.ipynb
```

## Running the notebooks

Install the libraries:

```bash
pip install notebook numpy pandas matplotlib seaborn scikit-learn torch torchvision
```

Then run `jupyter notebook` and open any notebook. The cats and dogs notebooks expect an NVIDIA GPU.

## Data

Large data files are not included in this repository.

| Topic | Data |
|---|---|
| 01, 02 | Defined inside the notebook |
| 03 | Included with scikit-learn |
| 04 | Downloaded automatically by the notebook |
| 05 | Cat and dog images, needed separately |
| 06 | `mnist_train.csv`, needed separately |

For topics 05 and 06, change the file path in the notebook to where you saved the data.
