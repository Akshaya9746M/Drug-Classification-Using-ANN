# Drug Classification Using Artificial Neural Network (ANN)

## 📌 Project Overview

This project focuses on predicting drug categories  Classification model using an Artificial Neural Network (ANN).

The objective is to classify patients into different drug categories based on patient-related features using deep learning techniques.

The project uses a healthcare dataset containing both categorical and numerical features and applies data preprocessing, feature encoding, model training, and prediction.

## 📂 Dataset Information

- **Dataset:** Drug200
- **Total Records:** 200
- **Target Column:** Drug
- **Problem Type:** Multi-Class Classification

### Dataset Features

| Feature | Description | Data Type |
|---|---|---|
| Age | Patient age | Numerical |
| Sex | Patient gender | Categorical |
| BP | Blood pressure level | Categorical |
| Cholesterol | Cholesterol level | Categorical |
| Na_to_K | Sodium-to-potassium ratio | Numerical |
| Drug | Drug category | Categorical |

**Note:** Age and Sex columns were removed during preprocessing.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## ⚙️ Project Workflow

1. Data Loading
2. Data Exploration
3. Data Cleaning and Feature Selection
4. Data Visualization
5. Label Encoding
6. Feature and Target Separation
7. Train-Test Splitting
8. Feature Scaling
9. Artificial Neural Network Development
10. Model Training
11. Model Evaluation
12. Drug Category Prediction

## 📊 Data Visualization

A bar chart is used to visualize the distribution of different drug categories in the dataset.

## 🧠 ANN Model Architecture

The Artificial Neural Network consists of:

- Input Layer: 3 input features
- Hidden Layer 1: 3 neurons (ReLU)
- Hidden Layer 2: 10 neurons (ReLU)
- Hidden Layer 3: 6 neurons (ReLU)
- Output Layer: 5 neurons (Softmax)

### Model Parameters

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 100
- Batch Size: 12
- Evaluation Metric: Accuracy

## 🔍 Data Preprocessing

- Removed unnecessary columns (Age and Sex).
- Applied Label Encoding to categorical features.
- Separated independent and dependent variables.
- Split the dataset into 70% training and 30% testing data.
- Applied StandardScaler for feature scaling.

## 🎯 Prediction

The trained ANN model predicts one of the following drug categories:

- drugY
- drugX
- drugA
- drugC
- drugB

The Softmax activation function is used in the output layer for multi-class classification.

## 📈 Model Evaluation

The model is evaluated using the testing dataset to measure its classification performance.

Evaluation metric:
-Developed a multi-class Drug Classification model using an Artificial Neural Network (ANN). Performed data preprocessing, label encoding, and feature scaling using Python and Scikit-learn. Built and trained a deep learning model using TensorFlow and Keras, achieving **90% test accuracy** in predicting drug categories.

## 📁 Project Structure

```text
Drug-Classification-ANN/
│
├── 3.drugs.ipynb
├── drug200.csv
└── README.md
