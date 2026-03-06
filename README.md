# 🦗 Insect Classification Using Image Processing and Deep Learning (CNN)

A MATLAB-based image processing and deep learning project that classifies insects (**Cicada** vs **Snail**) using a custom Convolutional Neural Network (CNN).

## 📌 Overview

This project implements a complete image classification pipeline using MATLAB's Image Processing Toolbox and Deep Learning Toolbox. The system processes raw insect images through preprocessing, enhancement, and segmentation stages before training a CNN model for binary classification.

**Best Accuracy Achieved: 95%** (Training 7)

## 🔬 Pipeline

| Stage | Description | MATLAB Functions |
|-------|-------------|-----------------|
| **1. Preprocessing** | Resize images to 600×600 | `imresize` (bicubic) |
| **2. Enhancement** | Denoise, smooth, equalize, sharpen | `imnlmfilt`, `imgaussfilt`, `adapthisteq`, `imsharpen`, `imadjust` |
| **3. Segmentation** | Convert to binary using Otsu's method | `rgb2gray`, `graythresh`, `imbinarize` |
| **4. Training** | Train a 3-layer CNN | `trainNetwork`, `trainingOptions` |
| **5. Testing** | Classify new images | `classify` |

## 🏗️ CNN Architecture

```
Input (600×600×1)
  → Conv2D(3×3, 8 filters) → BatchNorm → ReLU → MaxPool(3×3, stride=1)
  → Conv2D(3×3, 16 filters) → BatchNorm → ReLU → MaxPool(2×2, stride=2)
  → Conv2D(3×3, 32 filters) → BatchNorm → ReLU → MaxPool(3×3, stride=3)
  → Fully Connected (2 classes)
  → Softmax → Classification
```

**Training Configuration:**
- Optimizer: SGD with Momentum (sgdm)
- Learning Rate: 0.001
- Epochs: 10
- Validation Frequency: 30

## 📂 Project Structure

```
CS566 Project/
├── Old_InsectClass/          # Original raw images
│   ├── CICADA/               # 50 cicada images
│   └── SNAIL/                # 50 snail images
├── InsectClass/              # Preprocessed (resized 600×600)
│   ├── CICADANew/
│   └── SNAILNew/
├── InsectEnch/               # Enhanced images
│   ├── CICADAEnch/
│   └── SNAILEnch/
├── InsectSegment/            # Segmented (binary) images
│   ├── CICADASegment/
│   └── SNAILSegment/
├── InsectTesting/            # Test images and results
│   ├── TestingCicada10/
│   ├── TestingSnail10/
│   ├── CicadaResult/
│   └── SnailResult/
├── TrainingResults/          # Training progress graphs
├── --SourceCode--.txt        # Complete MATLAB source code
├── --TRAINING CNN DATA--.txt # 10 training experiment logs
└── REPORT_CS566_IMAGE PROSESSING_GROUP 3.pdf
```

## 📊 Dataset

| Class | Training Images | Test Images |
|-------|----------------|-------------|
| Cicada | 50 | 10 |
| Snail | 50 | 10 |

- Images resized to **600×600 pixels**
- Split: **40 training** / **10 validation** per class

## 🚀 How to Run

### Prerequisites
- MATLAB R2020a or later
- Image Processing Toolbox
- Deep Learning Toolbox

### Steps
1. Open MATLAB and navigate to the project directory
2. Run the **Preprocessing** code to resize images
3. Run the **Enhancement** code to enhance images
4. Run the **Segmentation** code to create binary masks
5. Run the **Training** code to train the CNN model
6. Run the **Testing** code to classify new insect images

> 📝 Source code for all steps is available in `--SourceCode--.txt`

## 📈 Training Experiments

| Training | Learning Rate | MaxPool Strides | Accuracy |
|----------|--------------|-----------------|----------|
| 1 | 0.001 | 2→1→3 | 60% |
| 2 | 0.005 | 2→1→3 | 75% |
| 3 | 0.05 | 2→1→3 | 50% |
| 4 | 0.1 | 3→3→3 | 50% |
| 5 | 0.0001 | 3→3→3 | 90% |
| 6 | 0.0001 | 3→3→3 | 85% |
| **7** | **0.001** | **1→2→3** | **95%** ✅ |
| 8 | 0.01 | 2→2→3 | 50% |
| 9 | 0.01 | 1→2→3 | 75% |
| 10 | 0.1 | 1→2→3 | 50% |

## 🎥 Demo Video

[![Demo Video](https://img.shields.io/badge/YouTube-Demo-red?style=for-the-badge&logo=youtube)](https://youtu.be/4cfmIwSujsg)

## 👥 Course Info

- **Course:** CS566 - Image Processing
- **Group:** 3
