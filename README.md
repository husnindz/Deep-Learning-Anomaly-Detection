# 🚀 Deep Learning Anomaly Detection for Machine Failure Prediction

This project focuses on anomaly detection in industrial machine data using deep learning approaches, specifically **LSTM** and **Transformer Autoencoder**.

Unlike traditional time series problems, this dataset does **not contain timestamps**, therefore the modeling approach is based on **sequential patterns (sequence-based learning)** rather than time-dependent forecasting.

The goal is to identify abnormal machine behavior to support **predictive maintenance**, reduce failure risks, and improve operational efficiency.

---

## 📊 Dataset

- Source: [AI4I 2020 Predictive Maintenance Dataset](https://www.kaggle.com/datasets/stephanmatzka/predictive-maintenance-dataset-ai4i-2020)
- Type: Industrial sensor data
- Characteristics:
  - No timestamp
  - Sequential data
  - Contains machine operating conditions and failure indicators

---

## ⚙️ Project Workflow

### 1. Data Understanding
- Analyze dataset structure and features
- Identify target variables and anomaly labels
- Understand machine behavior patterns

### 2. Data Preprocessing
- Handle missing values (if any)
- Feature selection & normalization
- Convert data into sequences for modeling
- Train-test split for model evaluation

### 3. Exploratory Data Analysis (EDA)
- Analyze feature distributions
- Identify correlations between variables
- Detect potential anomaly patterns

### 4. Modeling

#### 🔹 LSTM Autoencoder
- Learn normal sequence patterns
- Detect anomalies based on reconstruction error

#### 🔹 Transformer Autoencoder
- Capture complex relationships in sequences
- Improve anomaly detection performance

### 5. Evaluation
- Evaluate model using reconstruction error
- Compare model performance
- Identify anomaly detection capability

---

## 🧠 Key Concept

This project uses:
- **Sequence-based learning** (not time-series forecasting)
- **Unsupervised anomaly detection**
- **Reconstruction error-based detection**

---

## 📈 Results

- Successfully detected abnormal machine patterns
- Transformer model shows better performance in capturing complex relationships
- Provides insights for early failure detection

---

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow / Keras
- Matplotlib & Seaborn

---

## 📌 Future Improvements

- Generate synthetic timestamp features to simulate temporal behavior and enable time-based anomaly analysis
- Integrate with monitoring dashboard
- Optimize model performance
- Experiment with other architecture

---

## 👤 Author

- GitHub: [husnindz](https://github.com/husnindz)

---
