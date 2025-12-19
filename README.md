# Autoencoder for Anomaly Detection

## 🚀 Project Overview

This project demonstrates how to use **Autoencoders** for **unsupervised anomaly detection**. The model learns normal patterns in data and flags deviations as anomalies.

**Use Cases:**

- Network intrusion detection
- Industrial / IoT sensor anomaly detection

**Techniques Used:**

- Encoder–Decoder architecture
- Reconstruction loss
- Threshold-based anomaly scoring

---

## 📊 Dataset

- **KDD Cup 99 Dataset** – for detecting network intrusions
- **Industrial Sensor Datasets** – for detecting machine or process anomalies

> The autoencoder is trained **only on normal data**, so it can detect anomalies without prior labeling.

---

## 🧩 Features

- Fully unsupervised learning
- Works on both network and sensor datasets
- Easily extendable to time-series using LSTM autoencoders

---

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/autoencoder-anomaly-detection.git

# Change directory
cd autoencoder-anomaly-detection

# Install dependencies
pip install -r requirements.txt
```

---

## 🏗️ How to Run

1. **Load dataset** – replace `dataset.csv` with your data.
2. **Preprocess data** – handle categorical columns and scale features.
3. **Train autoencoder** – train only on normal data.
4. **Detect anomalies** – compute reconstruction error and flag anomalies above threshold.

Example in Python:

```python
# Load dataset
data = pd.read_csv("dataset.csv")

# Encode categorical columns
cat_cols = data.select_dtypes(include='object').columns
data_encoded = pd.get_dummies(data, columns=cat_cols, drop_first=True)

# Scale data
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
data_scaled = scaler.fit_transform(data_encoded)

# Build & train autoencoder
# (see notebook for full model code)
```

---

## 📈 Results

- Normal data shows **low reconstruction error**
- Anomalies show **high reconstruction error**
- Threshold selection affects detection sensitivity

---

## 🔧 Future Improvements

- Implement **LSTM Autoencoders** for time-series data
- Experiment with different **thresholding strategies**
- Evaluate using precision, recall, and F1-score if labels are available

---

## 📚 References

- [KDD Cup 99 Dataset](http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html)
- Goodfellow et al., _Deep Learning_, 2016
