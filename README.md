# 🩺 Chest X-Ray Pneumonia Detection using EfficientNet-B0

## 📌 Project Overview

This project builds a deep learning model to classify Chest X-Ray images as:

- ✅ Normal
- ❌ Pneumonia

The model uses a pretrained **EfficientNet-B0** architecture and applies **Grad-CAM (via Captum)** for visual explainability.

This allows not only prediction but also understanding *where the model is looking* in the X-ray image.

---

## 🧠 Model Architecture

- Pretrained EfficientNet-B0 (ImageNet weights)
- Final classifier modified for 2 classes
- Transfer learning approach
- Evaluation using classification metrics

---

## 📂 Dataset Structure

Expected folder structure:
chest_xray/
│
├── train/
│ ├── NORMAL/
│ └── PNEUMONIA/
│
├── val/
│ ├── NORMAL/
│ └── PNEUMONIA/
│
└── test/
├── NORMAL/
└── PNEUMONIA/


Dataset loaded using:
torchvision.datasets.ImageFolder


---

## 🔍 Explainability with Grad-CAM

This project uses:
captum.attr.LayerGradCam


Grad-CAM helps visualize:

- Important regions in X-ray
- Lung infection focus areas
- Model attention zones

This improves model interpretability — very important in medical AI.

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Grad-CAM visualizations

---

## 🛠️ Tech Stack

- Python 3.10+
- PyTorch
- Torchvision
- Captum (Grad-CAM)
- Scikit-learn
- Matplotlib

---
Key Highlights

Transfer Learning with EfficientNet

Medical Image Classification

Model Explainability (Grad-CAM)

Clean PyTorch Pipeline

Production-ready structure possible