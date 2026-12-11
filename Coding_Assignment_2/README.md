# 🧬 Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

## 📌 Project Overview

This project focuses on **ECG Arrhythmia Classification using Federated Learning** with the **ECG5000 Dataset**.

The main objective is to implement a privacy-aware federated learning simulation where multiple clients collaboratively train a global deep learning model without directly sharing their raw ECG data.

A **1D Convolutional Neural Network (1D CNN)** is used as the classification model, and **Federated Averaging (FedAvg)** is applied to aggregate locally trained model parameters.

Three experiments are implemented:

- 🌐 Federated Learning with IID Data Distribution
- 🔀 Federated Learning with Non-IID Data Distribution
- 🧠 Centralized CNN Training (Baseline)

The performance of these approaches is evaluated and compared using multiple classification and system-performance metrics.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Understand and preprocess the ECG5000 dataset.
2. Implement a 1D CNN for ECG arrhythmia classification.
3. Simulate multiple clients in a federated learning environment.
4. Implement IID and Non-IID data distribution among clients.
5. Apply the Federated Averaging (FedAvg) algorithm.
6. Compare federated learning performance with centralized training.
7. Evaluate classification performance using multiple metrics.
8. Analyze communication costs and aggregation time.
9. Visualize model performance and experimental results.

---

# 🧬 Dataset

## ECG5000 Dataset

The **ECG5000 Dataset** is used for this project. It contains electrocardiogram (ECG) time-series data for heartbeat classification.

The dataset is automatically downloaded by the project code. The script attempts direct dataset files first and then archive sources.

### Dataset Information

| Property | Value |
|---|---|
| Dataset | ECG5000 |
| Data Type | ECG Time-Series |
| Feature Type | Numerical |
| Problem Type | Multiclass Classification |
| Number of Classes | 5 |
| Input Format | 1D ECG Signal |

### Data Preprocessing

The project performs the following preprocessing operations:

- Dataset downloading and validation
- Combining the official ECG5000 train and test subsets
- Creating a new stratified global train/test split
- Preparing training and validation data
- Distributing training data among federated clients

**Note:** The project combines the official train and test subsets and then creates a new stratified 80/20 global split. Therefore, it does not preserve the original benchmark split.
**Dataset Source:** [ECG5000 Dataset - UCR Time Series Classification Archive](https://www.timeseriesclassification.com/description.php?Dataset=ECG5000)

---

# 🤝 Federated Learning Architecture

The project simulates a federated learning environment with multiple clients and a central server.

### Federated Learning Workflow

1. The global model is initialized on the server.
2. The server distributes the global model to participating clients.
3. Each client trains its local model using its own local dataset.
4. Clients send their updated model parameters to the server.
5. The server aggregates the received parameters using FedAvg.
6. The updated global model is distributed for the next communication round.
7. The process continues until all communication rounds are completed.

### Federated Learning Algorithm

**Federated Averaging (FedAvg)** is used for global model aggregation.

The aggregation process combines the locally trained model parameters from participating clients to update the global model.

### Client Configuration

| Parameter | Value |
|---|---:|
| Number of Clients | 5 |
| Communication Rounds | 20 |
| Local Epochs | 2 |
| Batch Size | 64 |
| Learning Rate | 0.001 |
| Client Fraction | 1.0 |
| Dirichlet Alpha | 0.3 |

---

# 🔀 Experimental Scenarios

Three experimental scenarios are implemented.

## 1. Federated Learning with IID Data

In the IID experiment, the training data is distributed among clients using an Independent and Identically Distributed approach.

Each client receives a relatively representative distribution of the training data.

## 2. Federated Learning with Non-IID Data

In the Non-IID experiment, the training data is distributed using a Dirichlet-based partitioning strategy.

The Dirichlet distribution introduces differences in class distribution among clients, allowing the project to investigate the impact of heterogeneous client data.

## 3. Centralized CNN Baseline

A centralized 1D CNN model is trained using centralized training data.

This experiment provides a baseline for comparing federated learning performance against conventional centralized training.

---

# 🧠 Deep Learning Model

## 1D Convolutional Neural Network (1D CNN)

A **1D CNN** is used to learn patterns and features from ECG time-series signals.

The model performs multiclass classification across the five ECG5000 classes.

The same model architecture is used in the federated and centralized experiments to support performance comparison.

### Model Configuration

| Parameter | Value |
|---|---|
| Model Architecture | 1D CNN |
| Framework | PyTorch |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Cross Entropy |
| Number of Classes | 5 |

---

# 📊 Model Evaluation Metrics

The models are evaluated using the following classification metrics:

- Accuracy
- Precision (Macro)
- Precision (Weighted)
- Recall (Macro)
- Recall (Weighted)
- F1-score (Macro)
- F1-score (Weighted)
- ROC-AUC (Macro)
- PR-AUC (Macro)
- Confusion Matrix
- Classification Report

### System Performance Metrics

The project also evaluates federated system performance using:

- Communication Cost (MB)
- Aggregation Time (Seconds)

These metrics help analyze the communication overhead and server-side aggregation cost of federated learning.

---

# 📈 Result Visualization

The project generates multiple figures to visualize and compare experimental performance.

### Generated Performance Figures

- 📊 Accuracy Comparison
- 📊 Precision Comparison
- 📊 Recall Comparison
- 📊 F1-score Comparison
- 📊 ROC-AUC and PR-AUC Comparison
- 📊 IID vs Non-IID Performance Gap
- 📈 Test Accuracy vs Communication Rounds
- 📈 Macro F1 vs Communication Rounds
- 📈 Client Validation Performance
- 📈 Centralized CNN Training Curve

The final comparison includes:

- Federated IID
- Federated Non-IID
- Centralized CNN

**Note:** Actual evaluation scores depend on the training execution. Please refer to the generated result files for the actual experimental values.

---

# ⚙️ Technologies and Libraries

The following technologies and Python libraries are used:

| Technology / Library | Purpose |
|---|---|
| Python | Programming Language |
| Google Colab | Execution Environment |
| PyTorch | Deep Learning |
| NumPy | Numerical Operations |
| Pandas | Data Processing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Data Splitting and Evaluation |
| Requests | Dataset Downloading |

---

# 🚀 How to Run the Project

The project is designed to run in **Google Colab**.

### Step 1: Open Google Colab

Visit:

https://colab.research.google.com/

Create a new notebook.

### Step 2: Select Runtime

Go to:

`Runtime → Change runtime type`

Select **T4 GPU** (recommended). CPU execution is also supported.

### Step 3: Install Required Libraries

Run the following command in the first code cell:

```python
%pip install -q numpy pandas matplotlib seaborn scikit-learn torch requests
```

### Step 4: Run the Project Code

Copy the complete Python script into a second code cell.

Run the script from Part 1 onward.

### Step 5: Wait for Experiments

The script will automatically:

1. Download and prepare the ECG5000 dataset.
2. Perform data preprocessing.
3. Create five simulated federated clients.
4. Execute IID federated learning.
5. Execute Non-IID federated learning.
6. Train the centralized CNN baseline.
7. Evaluate all experimental models.
8. Generate performance graphs and result files.
9. Package the results into a ZIP archive.

### Step 6: Download Results

After successful execution, the project generates:

```text
/content/ECG5000_Federated_Results.zip
```

To download the ZIP file automatically, uncomment the following lines at the end of the script:

```python
from google.colab import files
files.download(RESULTS_ZIP)
```

---

# 📁 Project Output Structure

After running the experiments, the project generates result and model directories.

```text
ECG5000_Federated_Learning/
│
├── results/
│   ├── final_model_comparison.csv
│   ├── system_performance.csv
│   ├── experiment_configuration.json
│   ├── accuracy_vs_round.png
│   ├── macro_f1_vs_round.png
│   ├── client_validation_performance.png
│   ├── centralized_training_curve.png
│   ├── step35_accuracy_comparison.png
│   ├── step35_precision_comparison.png
│   ├── step35_recall_comparison.png
│   ├── step35_f1_comparison.png
│   ├── step35_auc_comparison.png
│   └── step35_iid_non_iid_gap.png
│
├── models/
│   └── Saved model files
│
└── ECG5000_Federated_Results.zip
```

*The structure above illustrates the expected output organization; the exact files depend on the executed code.*

---

# 🔒 Privacy and Security Considerations

This project demonstrates a simulated federated learning environment.

- Raw ECG samples remain in each simulated client's local data loader during the training loop.
- Clients collaboratively train a global model through parameter aggregation.
- The global test set is kept separate from client training data.

**Important Limitation:** This implementation does not provide formal Differential Privacy, Encryption, or Secure Aggregation. It is a federated learning simulation running within a single Google Colab environment, not a deployment across independent devices or institutions.

---

# ⚠️ Important Notes

- The project uses five simulated clients.
- IID and Dirichlet-based Non-IID data distributions are compared.
- FedAvg is used for global model aggregation.
- Communication cost is an estimated model upload/download volume.
- Aggregation time measures server-side aggregation time, not actual network latency.
- The global test set is evaluated during communication rounds to generate learning curves. These test results should not be used for hyperparameter tuning or model selection.
- Actual performance metrics may vary depending on runtime hardware and random initialization.

---

# 👨‍💻 Author

**Project:** Privacy-Preserving Federated Learning for ECG Arrhythmia Classification

**Dataset:** ECG5000

**Model:** 1D CNN

**Federated Learning Algorithm:** FedAvg

**Platform:** Google Colab

---

# ⭐ Acknowledgement

This project is developed for academic and educational purposes to explore Federated Learning, Deep Learning, ECG Arrhythmia Classification, and privacy-aware collaborative model training.

If you find this project useful, consider giving the repository a ⭐ on GitHub!
