
# 🔐 Privacy-Preserving Federated Learning with Zero-Knowledge Proofs & Oblivious Transfer

## 📌 Project Overview

This project implements an educational **Federated Learning (FL)** prototype integrating **Zero-Knowledge Proofs (ZKP)** and **Oblivious Transfer (OT)**.

The main objective is to demonstrate how multiple clients can collaboratively train a global machine learning model while adding:

- **ZKP-based update verification** to detect modified client updates.
- **OT-based private selection** to demonstrate selection of one item without directly revealing the selected index to the sender.
- **Federated Averaging (FedAvg)** to aggregate client model updates.

The project uses a small Multi-Layer Perceptron (MLP) trained on the **Scikit-learn Digits Dataset**.

Three experiments are implemented:

1. Plain Federated Learning using FedAvg.
2. Federated Learning using FedAvg + ZKP.
3. Federated Learning using FedAvg + ZKP + OT.

> **Note:** This is an educational prototype, not a production-ready secure federated learning system.

---

## 🎯 Project Objectives

1. Understand Federated Learning.
2. Divide a dataset among multiple simulated clients.
3. Train local machine learning models.
4. Aggregate client updates using FedAvg.
5. Implement a Schnorr-style proof linked to a client update digest.
6. Verify model update commitments.
7. Demonstrate RSA-based 1-out-of-N Oblivious Transfer.
8. Compare model performance and cryptographic overhead.
9. Visualize experimental results.

---

## 🧬 Dataset

### Scikit-learn Digits Dataset

The Digits dataset contains grayscale handwritten digit images representing numbers from 0 to 9.

| Property | Value |
|---|---|
| Dataset | Scikit-learn Digits |
| Total Samples | 1,797 |
| Image Size | 8 × 8 pixels |
| Number of Features | 64 |
| Number of Classes | 10 |
| Target Labels | 0–9 |
| Target Column | `target` |
| Problem Type | Multiclass Classification |

### Data Preprocessing

- Load the Digits dataset.
- Normalize pixel values by dividing by 16.
- Split the data into 75% training and 25% testing.
- Divide training data among five clients.
- Convert the data into PyTorch tensors.

A CSV version is also included as `digits_dataset.csv`.

The main Python script loads the dataset directly through Scikit-learn rather than reading the CSV.

---

## 🤝 Federated Learning Architecture

The project simulates five clients and one central server.

### Workflow

1. The server initializes a global MLP model.
2. The global model is used to initialize local client models.
3. Each client trains using its own local dataset.
4. Clients calculate their model updates.
5. Clients generate proofs in the ZKP experiments.
6. The server verifies client updates.
7. Invalid or modified updates are rejected in ZKP experiments.
8. The server aggregates accepted updates using FedAvg.
9. The global model is evaluated.
10. The process repeats for five communication rounds.

### Client Configuration

| Parameter | Value |
|---|---:|
| Number of Clients | 5 |
| Communication Rounds | 5 |
| Local Epochs | 1 |
| Batch Size | 32 |
| Learning Rate | 0.03 |
| Aggregation | FedAvg |

---

## 🔏 Zero-Knowledge Proof (ZKP)

A Schnorr-style proof is implemented to demonstrate knowledge of a secret scalar associated with a model update commitment.

### ZKP Workflow

1. The client calculates a SHA-256 digest of its model update.
2. The digest is mapped to a scalar.
3. The client generates a public commitment.
4. The client creates a Schnorr-style proof.
5. The server verifies the proof.
6. The server checks whether the received update matches the commitment.

A deliberately modified update is introduced during the first communication round. Since the proof is generated before the modification, the ZKP experiments should reject the modified update.

### Important Security Limitation

The demonstration uses a very small group (`p = 23`, `q = 11`). It is not cryptographically secure.

This implementation verifies update commitment integrity. It does not implement a full zero-knowledge proof of an L2-norm or range constraint. The update-norm threshold is checked separately by the server.

---

## 🔐 Oblivious Transfer (OT)

The project demonstrates textbook RSA-based 1-out-of-N Oblivious Transfer.

The sender offers several messages, while the receiver selects one message.

### OT Workflow

1. The sender generates an RSA key pair.
2. The sender creates random offsets for available messages.
3. The receiver creates a random secret and masks it using the selected offset.
4. The sender derives candidate keys.
5. AES-GCM is used to encrypt the messages.
6. The receiver decrypts the selected message.

### Example Choices

- Model slice A: First-layer parameters.
- Model slice B: Second-layer parameters.
- Model slice C: Classifier parameters.
- Model slice D: Normalization parameters.

The OT demonstration is separate from the FedAvg aggregation calculation.

### Important OT Limitation

The implementation is an educational construction using short demonstration key sizes. It is not suitable for real confidential information or production deployment.

---

## 🧠 Deep Learning Model

A Multi-Layer Perceptron (MLP) is used for digit classification.

| Layer | Configuration |
|---|---|
| Input Layer | 64 features |
| Hidden Layer | 64 neurons |
| Activation | ReLU |
| Output Layer | 10 classes |
| Optimizer | SGD |
| Loss Function | Cross Entropy |

**Framework:** PyTorch

---

## 🔀 Experimental Scenarios

### Experiment 1: Plain FedAvg

- Local training by five clients.
- FedAvg aggregation.
- No ZKP verification.
- No OT demonstration.

### Experiment 2: FedAvg + ZKP

- Local training by five clients.
- Schnorr-style proof generation.
- Server-side proof verification.
- Rejection of modified updates.
- FedAvg aggregation of accepted updates.

### Experiment 3: FedAvg + ZKP + OT

- All ZKP features.
- RSA-based 1-out-of-N OT demonstration.
- Measurement of OT transfer time.
- FedAvg aggregation of accepted updates.

---

## 📊 Evaluation Metrics

### Classification Metrics

- Accuracy
- Precision (Macro)
- Precision (Weighted)
- Recall (Macro)
- Recall (Weighted)
- F1-score (Macro)
- F1-score (Weighted)

### Security and Overhead Metrics

- Average ZKP proof generation time.
- Average ZKP verification time.
- Average OT transfer time.
- Number of injected attacks.
- Number of rejected updates.
- Injected-attack rejection rate.

The attack rejection rate describes the deliberately injected attack test. It is not a general measure of detection performance against all possible attacks.

---

## 📈 Result Visualization

The project generates three main figures:

1. `performance_comparison.png` — Accuracy and macro F1-score across communication rounds.
2. `classification_metrics.png` — Final classification metrics comparison.
3. `security_overhead.png` — Attack rejection rate and cryptographic overhead.

The project also saves final and round-by-round metrics in CSV files.

**Important:** Actual results depend on execution. Run the Python script and use its generated CSV files to report the real measurements.

---

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Google Colab | Execution environment |
| PyTorch | Deep learning |
| NumPy | Numerical operations |
| Pandas | Data processing |
| Matplotlib | Visualization |
| Scikit-learn | Dataset and evaluation |
| Cryptography | AES-GCM encryption |
| hashlib | SHA-256 hashing |
| secrets | Secure random values |

---

## 🚀 How to Run

### Step 1: Open Google Colab

Visit:

https://colab.research.google.com/

Create a new notebook.

### Step 2: Install Libraries

Run:

```python
!pip -q install torch scikit-learn matplotlib pandas cryptography
```

### Step 3: Upload the Python Script

Upload:

`assignment3_zkp_ot_federated_learning.py`

Alternatively, copy the complete Python code into a Colab cell.

### Step 4: Run the Code

Execute the script.

It automatically:

- Loads the Digits dataset.
- Creates five clients.
- Runs three experiments.
- Evaluates the models.
- Generates comparison figures.
- Saves result CSV files.

### Step 5: Download Results

Download the generated files from the Colab Files panel.

---

## 📁 Project Structure

```text
Assignment_3_ZKP_OT_FL/
│
├── assignment3_zkp_ot_federated_learning.py
├── digits_dataset.csv
├── README.md
│
└── results/
    ├── performance_comparison.png
    ├── classification_metrics.png
    ├── security_overhead.png
    ├── final_metrics.csv
    ├── plain_round_metrics.csv
    ├── zkp_round_metrics.csv
    └── zkp_ot_round_metrics.csv
```

The `results` folder is a suggested organization for GitHub. Move the generated output files into it before uploading if you want to use this structure.

---

## 🔒 Privacy and Security Considerations

This project demonstrates basic privacy-related cryptographic concepts.

However:

- Clients are simulated in one Python process.
- The server receives individual model updates.
- Secure aggregation is not implemented.
- Differential Privacy is not implemented.
- Homomorphic Encryption is not implemented.
- The toy Schnorr group is insecure.
- The server performs the update-norm check directly.
- The RSA OT construction is educational and not production-ready.

Therefore, this project should be considered a learning prototype rather than a complete privacy-preserving deployment.

---

## 📝 Conclusion

This project demonstrates the integration of Zero-Knowledge Proofs and Oblivious Transfer with Federated Learning.

A PyTorch MLP is trained using five simulated clients and the Scikit-learn Digits dataset. FedAvg is used for global model aggregation.

A Schnorr-style proof demonstrates model update commitment verification, while an RSA-based OT demonstration illustrates private selection of one item from a list.

Three experimental configurations are compared to study classification performance, attack rejection, and cryptographic overhead.

The project provides a practical educational introduction to Federated Learning and privacy-related cryptographic techniques.

---

## 👨‍💻 Project Information

- **Project:** Privacy-Preserving Federated Learning with ZKP and OT
- **Dataset:** Scikit-learn Digits
- **Model:** Multi-Layer Perceptron
- **Federated Algorithm:** FedAvg
- **Cryptographic Techniques:** Schnorr-style ZKP and RSA-based OT
- **Platform:** Google Colab
- **Language:** Python

---

## ⭐ Acknowledgement

This project is developed for academic and educational purposes to explore Federated Learning, Zero-Knowledge Proofs, Oblivious Transfer, and privacy-aware collaborative model training.
