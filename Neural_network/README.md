# Neural Network from Scratch for MNIST Digit Classification

This repository implements a fully connected feedforward neural network from scratch for handwritten digit classification using the MNIST dataset. The project focuses on building the complete learning pipeline without relying on high-level deep learning frameworks, providing a practical understanding of neural network training and optimization.

---

## Objectives

- Develop a feedforward neural network from scratch using NumPy.
- Implement forward propagation and backpropagation.
- Train the network using Gradient Descent.
- Classify handwritten digits from the MNIST dataset.
- Study the effect of hyperparameters on model performance.

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- TorchVision (Dataset Loading)

---

## Dataset

The project uses the **MNIST Handwritten Digits** dataset consisting of:

- 60,000 Training Images
- 10,000 Test Images
- 28 × 28 Grayscale Images
- 10 Output Classes (Digits 0–9)

---

## Neural Network Pipeline

- Data Normalization
- Image Flattening
- Weight Initialization
- Forward Propagation
- Backpropagation
- Gradient Descent
- Model Evaluation

---

## Features Implemented

- Fully Connected Feedforward Neural Network
- Configurable Hidden Layers
- Sigmoid Activation Function
- Softmax Output Layer
- Cross-Entropy Loss
- Batch Gradient Descent
- Learning Rate Analysis

---

## Hyperparameter Analysis

The project investigates the impact of:

- Learning Rate
- Number of Hidden Neurons
- Number of Training Epochs

on classification accuracy and convergence.

---

## Evaluation Metrics

- Classification Accuracy
- Training Loss
- Test Accuracy

---

## Key Learnings

- Built and trained a neural network without using TensorFlow or PyTorch.
- Developed a deeper understanding of forward propagation, backpropagation, and gradient descent.
- Analyzed how learning rate and network architecture influence convergence and model performance.

---

## Future Improvements

- ReLU Activation Function
- Mini-Batch Gradient Descent
- Adam Optimizer
- Dropout Regularization
- Multi-Layer Neural Networks
- Convolutional Neural Networks (CNNs)