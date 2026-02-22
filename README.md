# Complex-Valued U-Net for Fourier Ptychographic Microscopy (FPM)

## Overview
This project implements a physics-informed complex-valued U-Net to reconstruct high-resolution amplitude and phase images from low-resolution Fourier Ptychographic Microscopy (FPM) measurements.

Traditional FPM reconstruction relies on iterative phase retrieval methods that are computationally intensive and sensitive to noise. This approach replaces iterative optimization with a deep learning model that learns the reconstruction directly while maintaining physical consistency.

The network reconstructs both amplitude and phase information from multiplexed low-resolution measurements.

---

## Method Summary

### Input
- Low-resolution image stack captured under multiple illumination angles
- Each measurement corresponds to a different LED illumination condition

### Model Architecture
The reconstruction network is a complex-valued U-Net consisting of:

- Encoder–decoder structure  
- Skip connections for spatial detail recovery  
- Residual correction to refine reconstruction  
- Custom complex-valued layers for magnitude and phase processing  

Complex operations include:
- Complex convolution
- Complex pooling and normalization
- Complex activation functions

### Output
- High-resolution complex field reconstruction:
  - Amplitude
  - Phase

---

## Dataset

Synthetic FPM datasets simulate realistic microscope acquisition conditions:

- Approximately 293 images per measurement set
- Low-resolution intensity measurements
- High-resolution reconstruction target
- Magnitude and phase normalization during preprocessing

---

## Training

### Loss Function
Mean Squared Error (MSE) between simulated measurements from the forward model and the input measurements.

### Optimizer
Adam optimizer with learning rate scheduling.

### Training Notes
- Small batch size due to memory requirements
- Checkpoints saved periodically
- Training loss monitored for convergence

---

## Evaluation

Reconstruction quality is evaluated using Peak Signal-to-Noise Ratio (PSNR).

Higher PSNR indicates better reconstruction fidelity. Training progressively improves reconstruction sharpness and reduces artifacts.

---

## Project Structure
