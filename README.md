# Face Recognition using PCA and Artificial Neural Networks

## 📌 Project Overview

This project implements a **Face Recognition System** using:

- **Principal Component Analysis (PCA)** for dimensionality reduction (Eigenfaces approach)
- **Artificial Neural Networks (ANN)** for classification

The system reduces high-dimensional facial image data into principal components and uses a neural network to accurately classify and recognize faces.

This notebook was developed and executed using **Google Colab (Python)**.

---

## 🧠 Key Concepts Used

- Principal Component Analysis (PCA)
- Eigenfaces
- Artificial Neural Networks (ANN)
- Image preprocessing
- Model training and evaluation
- Classification metrics

---

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras (if used in your notebook)
- Google Colab

---

## 📂 Project Structure

Face-Recognition-PCA-ANN/
│
├── PCA_ANN_Face_Recognition.ipynb
├── README.md
└── datasetfile


---

## 🚀 How It Works

1. Load and preprocess facial image dataset
2. Flatten image matrices into feature vectors
3. Apply PCA to reduce dimensionality
4. Select principal components (Eigenfaces)
5. Train ANN classifier on reduced dataset
6. Evaluate model performance
7. Predict and recognize faces

---

## 📊 Model Pipeline

### Step 1: Data Preprocessing
- Image normalization
- Reshaping and flattening

### Step 2: PCA (Dimensionality Reduction)
- Compute covariance matrix
- Extract eigenvalues and eigenvectors
- Select top principal components

### Step 3: ANN Model
- Input layer (PCA components)
- Hidden layers
- Output layer (Face classes)
- Model training and validation

---

## 📈 Results

The model performance is evaluated using:

- Accuracy
- Loss
- Confusion Matrix (if implemented)
- Visualization of predictions

*(Refer to notebook output cells for detailed performance results.)*

---
