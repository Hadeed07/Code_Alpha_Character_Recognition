# Handwritten Character Recognition
### CodeAlpha Machine Learning Internship — Task 3

---

## 📌 Project Overview

This project recognizes handwritten digits and characters using Convolutional Neural Networks (CNN). Trained on both MNIST (digits) and EMNIST (characters) datasets, the model can identify handwritten digits 0-9 and characters A-Z with high accuracy.

**Bonus:** Also includes a fully connected Neural Network built from scratch using only NumPy — implementing forward propagation, backpropagation, and mini-batch SGD manually — achieving 98% accuracy without any deep learning frameworks.

---

## 🎯 Objective

Identify handwritten digits and characters from images using deep learning and image processing techniques.

---

## 📊 Datasets

**Dataset 1 — MNIST (Digits)**
- Source: tensorflow.keras.datasets
- Training samples: 60,000
- Test samples: 10,000
- Image size: 28×28 pixels (grayscale)
- Classes: 10 (digits 0-9)

**Dataset 2 — EMNIST Balanced (Characters)**
- Source: Kaggle
- Training samples: 112,800
- Test samples: 18,800
- Image size: 28×28 pixels (grayscale)
- Classes: 47 (digits + uppercase + lowercase letters)

---

## 🔧 Tech Stack

- Python 3.x
- TensorFlow / Keras
- NumPy
- Matplotlib
- Flask (Web Interface)

---

## ⚙️ ML Pipeline

1. Data Loading and Preprocessing
2. Pixel Normalization (0-255 → 0-1)
3. Reshaping (add channel dimension for CNN)
4. CNN Architecture Design
5. Model Training with Early Stopping
6. Model Evaluation
7. Model Saving (.h5)

---

## 🏗️ CNN Architecture

```
Input (28×28×1)
        ↓
Conv2D(32, 3×3, ReLU)
        ↓
MaxPooling2D(2×2)
        ↓
Conv2D(64, 3×3, ReLU)
        ↓
MaxPooling2D(2×2)
        ↓
Flatten
        ↓
Dense(128, ReLU)
        ↓
Dense(10/47, Softmax)
```

Total Parameters: 224,034 (MNIST) / 229,807 (EMNIST)

---

## 📈 Results

### MNIST (Digits)

| Metric | Value |
|--------|-------|
| Test Accuracy | **99.11%** |
| Test Loss | 0.0544 |
| Epochs trained | 10 |

### EMNIST (Characters)

| Metric | Value |
|--------|-------|
| Test Accuracy | **86.80%** |
| Epochs trained | 10 |

### NumPy Neural Network (Bonus)

| Metric | Value |
|--------|-------|
| Training Accuracy | 97.18% |
| Validation Accuracy | **98.00%** |
| Implementation | Pure NumPy only |
| Optimizer | Mini-batch SGD |

---

## 🔑 Key Findings

- CNN preserves spatial relationships between pixels — critical for image recognition
- EMNIST accuracy (86.80%) lower than MNIST (99.11%) due to 47 classes vs 10 and visually similar characters (0 vs O, 1 vs l vs I)
- MaxPooling provides spatial invariance — shifted characters still recognized correctly
- Building from scratch with NumPy achieved 98% validation accuracy — comparable to Keras implementation

---

## 🚀 How to Run

```bash
# Clone repository
git clone https://github.com/YourUsername/CodeAlpha_HandwrittenRecognition

# Install dependencies
pip install -r requirements.txt

# Train CNN model
python train_model.py

# Run Flask app
python app.py
```

Then open http://localhost:5000 in your browser and upload a handwritten digit image.

---

## 📁 Project Structure

```
CodeAlpha_HandwrittenRecognition/
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── uploads/
├── train_model.py
├── numpy_nn.py
├── app.py
├── mnist_model.h5
├── emnist_model.h5
├── requirements.txt
└── README.md
```

---

## 📦 Requirements

```
tensorflow
numpy
matplotlib
flask
```

---

## 👤 Author

CodeAlpha Machine Learning Internship
May–June 2026
