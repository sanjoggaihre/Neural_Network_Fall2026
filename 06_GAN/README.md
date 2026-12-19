# Generative Adversarial Network (GAN) on MNIST

Two networks trained against each other to generate images of handwritten digits.

## What the code does

- The **generator** turns random numbers into a 28x28 image.
- The **discriminator** predicts whether an image is real or generated.
- For each real image, the discriminator trains on one real and one generated image. The generator then trains to make the discriminator label its output as real.

Both networks are fully connected with one hidden layer of 200 units. Training is one pass over the 60,000 MNIST training images, one image at a time.

## Why we did this

The earlier projects classify existing data. A GAN creates new data instead. We built three versions to see a common GAN problem, mode collapse, and try ways to reduce it.

| Notebook | Changes | Why |
|---|---|---|
| `GAN_MNIST_Ver0-Template.ipynb` | Sigmoid activations, mean squared error, SGD, one random input | Simple baseline |
| `GAN_MNIST_Ver1-Template.ipynb` | LeakyReLU, layer normalization, binary cross-entropy, Adam | Reduce vanishing gradients and saturation, and use a loss suited to real/fake classification |
| `GAN_MNIST_Ver2-Template.ipynb` | Version 1 with 100 random inputs to the generator | Give the generator more randomness for more varied images |

## Results

- **Version 0:** all six sample images look nearly identical, which shows mode collapse.
- **Version 1:** the samples show more than one digit-like shape, but they are noisy and several still look alike.
- **Version 2:** the saved notebook has only partial training output and no generated samples, so it needs a full run.

## Data

`mnist_train.csv` is not included. Each row has the label first, followed by 784 pixel values. Update the path in the `pd.read_csv` line to where you saved the file.
