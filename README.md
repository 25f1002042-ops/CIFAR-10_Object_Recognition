# CIFAR-10 Object Recognition (CNN)

This project implements a Convolutional Neural Network (CNN) using **TensorFlow/Keras** to classify images from the **CIFAR-10** dataset into 10 object categories.

The model is trained and evaluated end-to-end with a validation split, and performance is measured on the official CIFAR-10 test set.

---

## Dataset
**CIFAR-10** contains 60,000 color images (32×32 RGB) across 10 classes:
- airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck

Split:
- Training: 50,000 images  
- Test: 10,000 images  

---

## Model
A CNN-based classifier trained on normalized CIFAR-10 images.

Key steps:
- Image normalization (`/255.0`)
- Train/Validation split during training (`validation_split=0.2`)
- Model evaluation on test set
- Confusion matrix visualization for analysis

---

## Results
**Test Accuracy:** `81.48%`  
**Test Loss:** `0.6975`

Confusion matrix was generated to analyze class-wise performance.

---

## Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook




