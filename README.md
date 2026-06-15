# DDoS Attack Detection Using CNN

A binary classifier that detects DDoS attacks in container network traffic using a 1D Convolutional Neural Network (CNN). The model is trained on flow-level features extracted with **CICFlowMeter** and distinguishes **attack** traffic from **benign** traffic.


## Overview

This project implements an end-to-end machine learning pipeline for DDoS detection:

1. Load attack and benign CSV datasets from CICFlowMeter
2. Clean and balance the data
3. Standardize features and encode labels
4. Train a 1D CNN binary classifier
5. Evaluate performance with accuracy, precision, recall, F1 score, AUC, and a confusion matrix heatmap

## Features Used

The model uses **8 network flow features**:

| Feature | Description |
|---------|-------------|
| Flow Duration | Duration of the network flow |
| Fwd Packet Length Std | Standard deviation of forward packet lengths |
| ACK Flag Count | Number of ACK flags in the flow |
| Protocol | Network protocol used |
| Total Fwd Packet | Total number of forward packets |
| Total Bwd packets | Total number of backward packets |
| Total Length of Fwd Packet | Total length of forward packets |
| Total Length of Bwd Packet | Total length of backward packets |

## Dataset

- **Source:** CICFlowMeter flow data for container traffic
- **Classes:** `attack` (DDoS) and `Benign` (normal)
- **Sampling:** Attack traffic is capped at 1,000,000 rows; datasets are balanced by downsampling attack rows to match benign count (~689,505 each)
- **Total samples:** ~1,379,010 after merging



## Model Architecture

```
Conv1D (64 filters, kernel=2, ReLU)
  → Conv1D (32 filters, kernel=2, ReLU)
  → Flatten
  → Dense (1, Sigmoid)
```

| Property | Value |
|----------|-------|
| Input shape | `(8, 1)` |
| Loss | Binary cross-entropy |
| Optimizer | Adam |
| Total parameters | 4,513 |

## Results

On the held-out test set (20% split):

| Metric | Value |
|--------|-------|
| Accuracy | **99.96%** |
| Precision | 99.93% |
| Recall | 99.99% |
| F1 Score | 99.96% |
| AUC | 99.96% |
| False Positive Rate | 0.07% |
| False Negative Rate | 0.001% |

## Requirements

```
numpy
pandas
matplotlib
seaborn
tensorflow
keras
scikit-learn
tqdm
```

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn tensorflow scikit-learn tqdm
```

## Usage



1. Clone the repository:

   ```bash
   git clone https://github.com/reshwanthind/DDoS-Attack-Detection-.git
   cd DDoS-Attack-Detection-
   ```

2. Update dataset paths in the notebook (replace Google Drive paths with local paths)

3. Run the notebook with Jupyter:

   ```bash
   jupyter notebook CNN_Binary_Classifier_Container.ipynb
   ```

The trained model is saved as `cnn_container_model.keras` and can be reloaded to skip retraining.

## Project Structure

```
DDoS-Attack-Detection-/
├── CNN_Binary_Classifier_Container.ipynb   # Main training & evaluation notebook
└── README.md
```


## Acknowledgments

Based on DDoS attack detection research using CNN on CICFlowMeter container traffic data.
