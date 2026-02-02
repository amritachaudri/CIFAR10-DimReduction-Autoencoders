# Feature Extraction and Dimensionality Reduction via Autoencoders
This repository contains a comprehensive study on dimensionality reduction techniques applied to the **CIFAR-10** and **MNIST** datasets. The project explores the relationship between classical statistical methods (PCA) and neural network-based feature extraction (Autoencoders).

##  Project Overview
The core objective is to compare linear dimensionality reduction (PCA) with non-linear feature extraction (Convolutional and Dense Autoencoders) and evaluate their efficacy in classification tasks.

## Assignment Tasks

### Task 1: PCA & Logistic Regression
* **Pre-processing:** Conversion of CIFAR-10 RGB images to grayscale.
* **Dimensionality Reduction:** Implementation of standard PCA retaining **95% variance energy**.
* **Classification:** Comparison between **Standard PCA** and **Randomized PCA** using a Logistic Regression classifier.
* **Evaluation:** ROC curves for the test dataset.

### Task 2: Linear Autoencoder with Tied Weights
* Implementation of a single-layer autoencoder with a **linear activation function**.
* **Constraint:** Encoder and Decoder weight matrices are transposed ().
* **Analysis:** Comparison of learned weights against PCA eigenvectors to verify theoretical equivalence.

### Task 3: Deep Convolutional vs. Dense Autoencoders
* Comparison of reconstruction errors (MSE) between:
1. **Deep Convolutional Autoencoder**
2. **Single Hidden Layer Autoencoder** (Sigmoid/Linear)
3. **Three-Layer Dense Autoencoder** (Equal node distribution)

### Task 4: MNIST & 7-Segment Display Classification
* Training a Deep ConvAE on the MNIST dataset.
* Feature extraction from the latent space.
* Training an **MLP Classifier** to map digits to a **7-segment LED display** format.
* **Output:** Confusion matrix for the 10-digit to 7-segment mapping.
