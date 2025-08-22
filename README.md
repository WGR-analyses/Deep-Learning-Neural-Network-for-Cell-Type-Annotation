# Neural Network for Cell Type Annotation

This repository contains the code for a homework assignment focused on building a neural network from scratch using `numpy`. The goal is to classify cell types in a single-cell dataset from the Pancreas tissue.

## Project Overview

This project implements the fundamental components of a neural network without relying on high-level deep learning libraries like TensorFlow or PyTorch. The key building blocks implemented are:

*   **Fully-Connected Layer:** A standard linear layer that performs an affine transformation ($f(X) = X \cdot W + \vec{b}$).
*   **ReLU Activation:** A non-linear activation function to introduce complexity and allow the network to learn non-linear patterns.
*   **Softmax Cross-Entropy Loss:** A loss function suitable for multi-class classification, which measures the difference between the model's predicted probabilities and the true labels.
*   **Backpropagation:** The core algorithm for training the network, which involves a forward pass to compute outputs and a backward pass to compute gradients and update the network's parameters via stochastic gradient descent (SGD).

## Dependencies

The implementation relies on a few standard Python libraries for scientific computing and data handling:

*   `numpy`: For all numerical operations, including matrix multiplications and gradient computations.
*   `matplotlib`: For plotting the training and validation accuracy over epochs.
*   `tqdm`: To display a progress bar during the training process, which is helpful for monitoring the mini-batch iterations.

You can install these packages using pip:
```bash
pip install numpy matplotlib tqdm
```

## How to Use This Repository

The `.ipynb` file contains all the code and explanations for the project. To run it, you will need a Jupyter environment (such as Jupyter Notebook or JupyterLab). The dataset is provided in two `.csv` files:

*   `data.csv`: Contains the gene expression data for 8391 cells (samples) across 1000 genes (features). (not provided)
*   `label.csv`: Contains the corresponding cell type labels for each cell. (not provided)

The notebook loads this data, preprocesses it, splits it into training and validation sets, and then trains the neural network. The final output includes a plot of the training and validation accuracy, which should show that the model successfully learns to classify the cell types with high accuracy.

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/72486995/98e0c796-d1ad-4f53-8f5d-d5f649618cf6/Homework_1_Grossrieder_Wanchai_301436.ipynb)
