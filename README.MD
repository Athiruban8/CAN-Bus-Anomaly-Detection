# CAN Bus Intrusion Detection using LSTM Autoencoders

This repository contains the implementation of an unsupervised anomaly detection
system for Controller Area Network (CAN) bus traffic using an LSTM Autoencoder.
The model is built with PyTorch and is trained to identify malicious
cyberattacks on in-vehicle networks, including Denial-of-Service (DoS) and Fuzzy
attacks.

---

## Overview

The Controller Area Network (CAN) bus is the standard communication protocol in
modern vehicles. However, it was designed without security in mind and lacks
fundamental features like message authentication. This vulnerability allows
attackers with access to the bus to inject malicious messages, potentially
leading to system malfunctions and compromising vehicle safety.

This project addresses this security gap by implementing an LSTM Autoencoder, a
deep learning model well-suited for learning temporal patterns in sequential
data. By training the model exclusively on normal, attack-free CAN traffic, it
learns to accurately reconstruct legitimate message sequences. When confronted
with an anomalous sequence caused by an attack, the model's reconstruction error
spikes, allowing for effective, unsupervised intrusion detection.

---

## Key Features

- **Unsupervised Learning**: The model is trained solely on normal data, making
  it capable of detecting novel, unseen attacks without requiring labeled
  malicious data.
- **Temporal Analysis**: Leverages Long Short-Term Memory (LSTM) networks to
  capture the complex time-series dependencies and contextual patterns inherent
  in CAN bus traffic.
- **Attack Detection**: Effectively identifies various types of message
  injection attacks present in the dataset.
- **Comprehensive Evaluation**: Includes detailed visualizations to analyze
  model performance, including overall reconstruction error plots and deep dives
  into specific sequence reconstructions.

---

## Methodology

The project follows a standard machine learning workflow for unsupervised
time-series anomaly detection.

### Data Preprocessing

- Load raw CAN bus data from CSV files.
- Engineer a `time_delta` feature to capture time differences between
  consecutive messages.
- Treat hexadecimal `can_id` as a numerical feature.
- Split data chronologically into training (80%) and validation (20%) sets.
- Apply `MinMaxScaler`, fitted only on training data, to prevent data leakage.

### Sequence Creation

- Use a sliding window approach to convert messages into overlapping sequences
  of a fixed length.

### Model Training

- Train an LSTM Autoencoder to minimize the Mean Squared Error (MSE) between
  input sequences and reconstructed output.
- Training is performed only on attack-free data.
- Apply early stopping and checkpointing to save the best model and avoid
  overfitting.

### Threshold Determination

- Compute reconstruction errors on training data.
- Define the anomaly threshold as a high percentile (e.g., 98th) of training
  errors.
- Flag sequences with errors above this threshold as anomalies.

### Inference and Evaluation

- Preprocess attack datasets with the same scaler and sequencing.
- Use the trained model to calculate reconstruction errors and detect anomalies
  by comparing against the threshold.

---

## Model Architecture and Parameters

The LSTM Autoencoder consists of an **Encoder** and a **Decoder**.

- **Encoder**: LSTM layer that encodes input sequences into a fixed-size latent
  representation.
- **Decoder**: LSTM layer with a fully connected layer that reconstructs the
  input sequence from the latent representation.

### Model Summary

```
LSTMAutoencoder(
  (encoder): Encoder(
    (lstm): LSTM(11, 64, batch_first=True)
  )
  (decoder): Decoder(
    (lstm): LSTM(11, 64, batch_first=True)
    (fc): Linear(in_features=64, out_features=11, bias=True)
  )
)
```

### Parameter Calculation

- **Encoder LSTM**:
  `4 * ((input_dim * hidden_dim) + (hidden_dim^2) + 2 * hidden_dim)`  
  → `4 * ((11 * 64) + (64 * 64) + 2 * 64) = 19,712`
- **Decoder LSTM**: Same as encoder → `19,712`
- **Decoder Fully Connected Layer**:
  `(in_features * out_features) + out_features`  
  → `(64 * 11) + 11 = 715`

**Total Parameters** = 19,712 (Encoder) + 19,712 (Decoder LSTM) + 715 (Decoder
FC) = **40,139**

---

## Results and Visualizations

### Reconstruction Error on an Attack Dataset

Plots of reconstruction errors reveal clear spikes above the anomaly threshold
during attack periods, indicating successful detection.

### Sequence Reconstruction Analysis

By comparing high-error (anomalous) and low-error (normal) sequences:

- Normal sequences are reconstructed accurately.

- Attack sequences exhibit high reconstruction errors, validating anomaly
  detection.

## Dataset:

The dataset used is from the Hacking and Countermeasure Research Lab and can be
found [here](https://ocslab.hksecurity.net/Dataset/CAN-intrusion-dataset).

The `parse.py` file can be used to convert the logs to an operable csv file.
