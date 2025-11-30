# Wildfire Detection with Autoencoder Pre-Training

A deep learning pipeline for **early wildfire detection** in satellite imagery, combining:

- **Self-supervised autoencoder pretraining**
- **CNN-based encoder**
- **Binary wildfire classifier**
- **Transfer learning and fine-tuning**

Achieves **~97% macro F1** on the test set.

---

## 🚀 Features

- Autoencoder with 3 convolutional layers  
- Reconstruction-based self-supervision  
- Encoder transfer to final classifier  
- Binary cross-entropy classifier  
- Data augmentation (rotations, flips)  
- Threshold optimization  
- Training curves and evaluation metrics  