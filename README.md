# Date-Fruit-Classification-ANN
Date Fruit Classification using ANN and PyTorch
# Date Fruit Classification using ANN and PyTorch

## Project Overview
This project implements an Artificial Neural Network (ANN) using PyTorch to classify different varieties of date fruits based on their physical and morphological features.

The model is trained on the Date Fruit Dataset and performs multi-class classification using deep learning techniques.

---

## Objective
The main objective of this project is to:
- preprocess real-world agricultural data
- build a deep learning classification model
- classify date fruit categories accurately
- understand ANN implementation using PyTorch

---

## Technologies Used
- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Dataset Information

Dataset:
- `DateFruit_Dataset.csv`

The dataset contains multiple numerical features extracted from date fruits.

### Input Features
Examples of features:
- Area
- Perimeter
- Major Axis Length
- Minor Axis Length
- Eccentricity
- Convex Area
- Solidity
- Extent
- Roundness
- Compactness
- Shape Factors

### Target Variable
- `Class`
  - Represents different categories of date fruits

---

## Machine Learning Workflow

### 1. Data Preprocessing
- Dataset loading using Pandas
- Feature-target separation
- Label encoding
- Train-test splitting
- Feature scaling using `StandardScaler`

### 2. ANN Architecture

The Artificial Neural Network contains:

- Input Layer
- Hidden Layer 1 → 64 neurons + ReLU
- Hidden Layer 2 → 64 neurons + ReLU
- Output Layer → 7 classes

### 3. Model Training
- Loss Function: CrossEntropyLoss
- Optimizer: Adam Optimizer
- Framework: PyTorch

---

## Project Structure

```bash
Date-Fruit-Classification-ANN/
│
├── ANN_Classification.ipynb
├── DateFruit_Dataset.csv
├── README.md
├── LICENSE
└── .gitignore
