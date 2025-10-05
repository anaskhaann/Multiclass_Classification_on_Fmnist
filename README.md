#

## Multiclass Classification on Fashion MNIST with PyTorch

This repository demonstrates three approaches for multiclass classification on the Fashion MNIST dataset using PyTorch:

- **Artificial Neural Network (ANN)**
- **Convolutional Neural Network (CNN)**
- **Transfer Learning (VGG16)**

## Table of Contents

- [Project Overview](#project-overview)
- [Fashion MNIST Dataset](#fashion-mnist-dataset)
- [Approach 1: Artificial Neural Network (ANN)](#approach-1-artificial-neural-network-ann)
- [Approach 2: Convolutional Neural Network (CNN)](#approach-2-convolutional-neural-network-cnn)
- [Approach 3: Transfer Learning](#approach-3-transfer-learning)
- [Training and Evaluation](#training-and-evaluation)
- [Improving Accuracy](#improving-accuracy)
- [Results](#results)

---

## Project Overview

This project explores multiclass classification on the Fashion MNIST dataset using different deep learning architectures. The goal is to compare the performance of a simple ANN, a CNN, and a transfer learning approach using a pre-trained VGG16 model.

---

## Fashion MNIST Dataset

- The dataset consists of 28x28 grayscale images of fashion items, with 10 different classes.
- Each image is represented by 784 pixel values.
- Data normalization is performed by scaling pixel values between 0 and 1.

---

## Approach 1: Artificial Neural Network (ANN)

- Uses the entire Fashion MNIST dataset.
- The problem is a multiclass classification with 10 classes.
- Data is loaded and normalized.
- The ANN architecture consists of input, hidden, and output layers.
- Training and evaluation are performed on GPU for efficiency.

**Key Steps:**

1. Check GPU availability and move model/data to GPU.
2. Optimize GPU usage with larger batches and pinned memory.
3. Define a custom Dataset class and DataLoader for batching.
4. Build and train the neural network.
5. Evaluate the model and calculate accuracy.

---

## Approach 2: Convolutional Neural Network (CNN)

### What is CNN?

Convolutional Neural Networks are designed to process grid-like data (e.g., images). They excel at image classification and recognition tasks by learning spatial hierarchies of features.

**CNN Architecture:**

- **Feature Extraction:** Convolution and pooling layers extract key features from images.
- **Classification:** Fully connected layers classify the extracted features.

**Model Details:**

- Two pairs of convolution and pooling layers:
  - First pair: 32 filters (3x3), padding, max pooling (2x2, stride 2).
  - Second pair: 64 filters (3x3), padding, max pooling (2x2, stride 2).
- Features are flattened and passed to two hidden layers (128, 64 neurons).

**Data Preparation:**

- Reshape 784 features into 28x28 images.
- Specify channels (1 for grayscale).
- Normalize pixel values.

**Training Pipeline:**

- Define parameters and train the model.
- Evaluate on test and training data.

---

## Approach 3: Transfer Learning

### What is Transfer Learning?

Transfer learning reuses a model trained on one task for a different but related task. It leverages knowledge from a pre-trained model to improve efficiency and performance.

**Why Use Transfer Learning?**

- Deep learning models require large datasets and are computationally expensive.
- Transfer learning allows us to use pre-trained models (e.g., VGG16 trained on ImageNet) and fine-tune them for our task.

**How It Works:**

1. Pretrain on a large dataset.
2. Fine-tune on a smaller, task-specific dataset.
3. Freeze feature extraction layers and train only the classifier.

**Steps:**

1. Load the pre-trained VGG16 model.
2. Detach the original classifier and attach a new one.
3. Freeze feature extraction layers.
4. Transform grayscale images to match VGG16's expected RGB input.
5. Train and evaluate the model.

---

## Training and Evaluation

- Models are trained using PyTorch, with GPU acceleration where available.
- Evaluation is performed on both training and test datasets.
- Accuracy is calculated for each approach.

---

## Improving Accuracy

To further improve accuracy:

- Use the full dataset (requires GPU).
- Experiment with different optimizers.
- Tune hyperparameters (epochs, learning rates).
- Apply weight initialization techniques.
- Use dropout and regularization.
- Explore different model architectures.

---

## Results

| Model                     | Test Accuracy  | Training Accuracy |
| ------------------------- | -------------- | ----------------- |
| ANN                       | ~0.88          | ~0.97             |
| CNN                       | ~0.92          | ~0.99             |
| Transfer Learning (VGG16) | _See notebook_ | _See notebook_    |

---

## References

- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [Fashion MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)
- [VGG16 Paper](https://arxiv.org/abs/1409.1556)

---

Made with ❤️ By **Mohd Anas**
