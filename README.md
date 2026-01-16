# Machine Learning Assignments

This repository contains the complete set of **four core Machine Learning assignments** completed as part of the **Machine Learning course** at our university. All models are implemented **entirely from scratch using only NumPy** no high-level frameworks like scikit-learn, or TensorFlow were used for model logic (only for data loading).

The goal of these assignments was to deeply understand the mathematical foundations and inner workings of fundamental ML algorithms by coding them manually.

---

##  Assignment Overview

### **Assignment 1: Linear Regression on Student Performance**
- **Task**: Predict a student’s `Performance Index` using features like study hours, previous scores, sleep, etc.
- **Technique**: Linear regression with **gradient descent**, MSE loss, and feature normalization.
- **Dataset**: `Student_Performance.csv` (1000+ real-world student records).
- **Result**: Achieved strong predictive performance with clear convergence.

### **Assignment 2: Multiclass Softmax Classifier on MNIST**
- **Task**: Classify handwritten digits (0–9) from the MNIST dataset.
- **Technique**: Linear classifier with **softmax activation** and **cross-entropy loss**.
- **Implementation**: Full vectorized training with mini-batch gradient descent.
- **Result**: **90% test accuracy**, meeting expected performance.

### **Assignment 3: Multiclass SVM on MNIST (One-vs-Rest)**
- **Task**: Digit classification using Support Vector Machines.
- **Technique**: **One-vs-Rest strategy** with **hinge loss** and **L2 regularization**.
- **Key Insight**: Manual implementation of subgradients and margin-based updates.
- **Result**: **90% test accuracy**, demonstrating robust linear separation.

### **Assignment 4: 2-Layer Neural Network on MNIST**
- **Task**: Nonlinear digit recognition using a neural network.
- **Architecture**: 
  - Input → **ReLU hidden layer** (128 neurons) → **Softmax output**
  - Trained with **cross-entropy loss** and backpropagation.
- **Result**: **98% test accuracy** — exceeding the expected range (90–95%)!

--- 

## Technical Details
- **Language**: Python 3
- **Core Library**: `NumPy` (for all computations)
- **Data Loading**: `tensorflow.keras.datasets` (allowed per assignment rules)
- **Visualization**: `matplotlib`, `seaborn`
- **No external ML libraries** used for model building or training.

---

## Repository Structure
ml-assignments/
├── Assignment_1_Linear_Regression.ipynb
├── Assignment_2_Softmax_Classifier.ipynb
├── Assignment_3_Multiclass_SVM.ipynb
├── Assignment_4_Neural_Network.ipynb
├── Student_Performance.csv
└── README.md


---

## Educational Value
These assignments reinforce key concepts:
- Gradient descent & backpropagation
- Loss functions (MSE, cross-entropy, hinge)
- Regularization (L2)
- Activation functions (ReLU, softmax)
- Data preprocessing & evaluation metrics

Perfect for students wanting to **build intuition before using black-box libraries**.

---

## How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/ml-assignments.git
   cd ml-assignments

2. Install requirements:
    pip install numpy pandas matplotlib seaborn tensorflow
   
3. Open any .ipynb file in Jupyter Notebook or VS Code.
   
Course Instructor: Mr. Usama Ahmed Khan
University: Pak-Austria Fachhochschule Institute of Applied Sciences and Technology
Semester: Fall 2025
