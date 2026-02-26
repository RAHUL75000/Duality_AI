# Robust Multi-Class Semantic Segmentation  
### U-Net with ResNet50 Backbone

---

## 📌 Project Overview

This project implements a multi-class semantic segmentation model using a **U-Net architecture with a ResNet50 encoder backbone**.

The objective was to improve segmentation performance through systematic optimization of:

- Data preprocessing
- Model architecture
- Loss functions
- Fine-tuning strategy
- Evaluation diagnostics

Starting from a baseline **Mean IoU of 0.31**, we improved performance to **~0.58 mIoU** through structured experimentation and targeted improvements.

---

## 🎯 Key Results

| Metric | Score |
|--------|-------|
| Initial IoU | 0.31 |
| Final Validation mIoU | ~0.58 |
| Architecture | U-Net + ResNet50 |
| Loss Function | CrossEntropy + Dice Loss |

---

## 🏗 Model Architecture

- **Encoder:** ResNet50 (pretrained)
- **Decoder:** U-Net style upsampling with skip connections
- **Output:** Multi-class segmentation mask

Why this architecture?
- Strong feature extraction via ResNet
- Effective spatial reconstruction via U-Net
- Balanced performance between depth and efficiency

---

## 🧠 Training Strategy

### 1️⃣ Data Preprocessing
- Image resizing to uniform dimensions
- Mask class encoding verification
- Normalization for stable gradients
- Horizontal flip augmentation

### 2️⃣ Loss Function
We used a **combined loss function**:

- CrossEntropy Loss (pixel-wise classification)
- Dice Loss (handles class imbalance & boundary quality)

This significantly improved performance on minority classes.

### 3️⃣ Fine-Tuning Strategy
- Initially froze backbone
- Unfroze last two ResNet blocks
- Applied lower learning rate for encoder

This allowed controlled feature adaptation.

---

## 📊 Training Performance

### ✔ Loss Curve
- Smooth convergence
- No major overfitting observed

### ✔ Validation IoU
- Steady improvement from 0.31 to ~0.58
- Stable plateau near final epochs

---

## 📈 Performance Analysis

### Per-Class IoU
- Majority classes show strong performance
- Rare or occluded classes show lower IoU
- Dice Loss improved boundary consistency

### Confusion Matrix Insights
- Some confusion between visually similar classes
- Background class has highest confidence
- Minority classes have lower recall

---

## 🖼 Visual Results

- Random test predictions  
- Image vs Ground Truth vs Prediction comparisons  
- Before vs After improvement examples  

Qualitative analysis shows:
- Strong boundary detection
- Stable spatial segmentation
- Reduced false positives compared to baseline

---

## ⚠ Challenges Faced

### 1️⃣ Low Initial IoU (0.31)
Problem:
- Poor boundary detection
- Class imbalance

Solution:
- Introduced Dice Loss
- Improved normalization

Result:
IoU improved to ~0.44

---

### 2️⃣ Class Confusion
Problem:
- Visually similar classes misclassified

Solution:
- Unfroze backbone layers
- Lower LR for encoder
- Per-class diagnostic evaluation

Result:
Final IoU improved to ~0.58

---

## 🔍 Failure Case Analysis

Some failure scenarios include:

- Occluded objects
- Small object misclassification
- Overlapping class confusion

These provide direction for future improvements.

---

## 🚀 Future Improvements

- Advanced augmentation (color jitter, random crops)
- Focal + Dice hybrid loss
- Attention U-Net
- Transformer-based segmentation backbone
- Test-time augmentation
- Model compression for deployment

---

## 🔁 Reproducibility

### Environment
- Python: 3.x
- PyTorch: 2.x
- GPU: GPU T4 x 2
- Batch Size: 8
- Learning Rate: 1e-3
- Epochs: 10
- Image Size: 420 x 420

### To Run Training

```bash
python train.py

[Detailed PDF Link](https://docs.google.com/document/d/1aZKl4-zAWEX-g7i2tWBoBuOGcwYkGNVT/edit?usp=sharing&ouid=116173308485180403256&rtpof=true&sd=true)
