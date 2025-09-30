# DCGAN vs VAE: Generative Models Comparison

![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview
This repository contains a comparative implementation of two prominent generative AI architectures: **Deep Convolutional Generative Adversarial Networks (DCGAN)** and **Variational Autoencoders (VAE)**. The models are implemented in PyTorch and trained to generate images, specifically focusing on the Cats and Dogs subset of the CIFAR-10 dataset.

### Suggested GitHub Repository Titles
If you are pushing this to GitHub, here are a few optimized repository titles you can use:
- `DCGAN-vs-VAE-Image-Synthesis`
- `Generative-Models-DCGAN-VAE`
- `DCGAN-VAE-CIFAR10-Comparison`

## ✨ Features
- **DCGAN Implementation**: Includes a Deep Convolutional Generator and a Siamese Discriminator.
- **Feature Matching**: Uses feature extraction techniques in the Discriminator for more stable Generator training.
- **VAE Implementation**: Variational Autoencoder architecture for comparative analysis of image synthesis capabilities.
- **Dataset Preprocessing**: Custom dataloaders filtering the CIFAR-10 dataset to train exclusively on cat and dog images.
- **Visualization**: Helper functions to visualize real vs. generated batches of images as the models train.

## 📁 Repository Structure
```text
.
├── DCgan_vs_VAE.ipynb  # Main Jupyter Notebook containing the implementations and training loops
├── .gitignore          # Standard Python/PyTorch gitignore
└── README.md           # Project documentation
```

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed:
- Python 3.8+
- PyTorch & Torchvision
- Matplotlib
- Jupyter Notebook or JupyterLab

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/DCGAN-vs-VAE-Image-Synthesis.git
   cd DCGAN-vs-VAE-Image-Synthesis
   ```
2. Install the required dependencies:
   ```bash
   pip install torch torchvision matplotlib jupyter
   ```

### Usage
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook DCgan_vs_VAE.ipynb
   ```
2. Run the cells to download/prepare the CIFAR-10 dataset and begin the training loops. Generated samples will be periodically saved and displayed within the notebook.

> [!NOTE]
> The default dataset path in the notebook points to `/content/drive/MyDrive/datasets/cifar10`. You may need to update `data_root` to match your local data directory if you are not running it on Google Colab.

## 📊 Training Details
- **Optimizer**: Adam (`lr=0.0002`, `beta1=0.5`)
- **Loss Functions**: Binary Cross Entropy with Logits (`BCEWithLogitsLoss`), L1 Loss for Feature Matching.
- **Batch Size**: 64
- **Latent Dimension**: 100
