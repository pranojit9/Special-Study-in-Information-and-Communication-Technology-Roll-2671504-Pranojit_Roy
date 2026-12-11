🔐 Privacy-Preserving Federated Learning with Zero-Knowledge Proofs & Oblivious Transfer
📌 Project Overview
This project implements an educational Federated Learning (FL) prototype that combines Zero-Knowledge Proofs (ZKP) and 1-out-of-N Oblivious Transfer (OT).

The main objective is to demonstrate how multiple simulated clients can collaboratively train a global machine learning model while adding:
- ZKP-based update verification to detect modified or invalid client updates.
- OT-based private selection so a receiver can retrieve one selected item from a sender's list without revealing the selected index.
A small Multi-Layer Perceptron (MLP) is trained on the Scikit-learn Digits Dataset. Federated Averaging (FedAvg) is used to aggregate client updates.

Three experiments are implemented:
- 🌐 Plain Federated Learning using FedAvg
- 🔏 Federated Learning using FedAvg + ZKP
- 🔐 Federated Learning using FedAvg + ZKP + OT
The experiments compare classification performance, cryptographic processing overhead, and the rejection of a deliberately modified client update.
Research prototype: This implementation is intended for learning and demonstration. It does not provide production-grade cryptographic security or complete privacy-preserving aggregation. The security limitations are described below.

🎯 Project Objectives
The main objectives of this project are:
1. Understand the basic workflow of Federated Learning.
2. Load and preprocess the handwritten Digits dataset.
3. Implement a small neural network using PyTorch.
4. Simulate multiple clients training locally.
5. Apply Federated Averaging (FedAvg) to aggregate client updates.
6. Implement a Schnorr-style proof linked to a client update digest.
7. Verify client update commitments before aggregation.
8. Implement a textbook RSA-based 1-out-of-N OT demonstration.
9. Compare Plain FedAvg, FedAvg + ZKP, and FedAvg + ZKP + OT.
10. Evaluate classification metrics and cryptographic overhead.
11. Visualize model performance and experimental results.
🧬 Dataset
Scikit-learn Digits Dataset
The Digits Dataset contains small grayscale images of handwritten digits from 0 to 9. Each image is 8 × 8 pixels and is represented by 64 numerical pixel features.

The Python implementation loads the dataset using sklearn.datasets.load_digits().

A CSV version, digits_dataset.csv, is also provided separately for users who want to inspect or load the data from a file.
Dataset Information
Property	Value
Dataset	Scikit-learn Digits
Number of Samples	1,797
Image Size	8 × 8 pixels
Number of Features	64
Target Column	target
Number of Classes	10
Class Labels	0–9
Problem Type	Multiclass Classification
Feature Type	Numerical pixel intensity


Data Preprocessing
The project performs the following preprocessing operations:
- Load the Digits dataset.
- Scale pixel values from the original 0–16 range to approximately 0–1.
- Create a stratified 75/25 training and test split.
- Divide the training samples among five simulated clients.
- Create PyTorch tensors and DataLoaders for local client training.
Note: The provided CSV contains 1,797 rows, 64 pixel feature columns (pixel_0 to pixel_63), and one target column (target). The main script loads the same dataset directly from Scikit-learn; it does not automatically read the CSV file.
🤝 Federated Learning Architecture
The project simulates a federated learning environment with multiple clients and a central server.
Federated Learning Workflow
1. The global MLP model is initialized.
2. The server sends the current global model parameters to each client.
3. Each client trains a local model using its own local data.
4. Each client calculates its model update.
5. In ZKP experiments, the client creates a Schnorr-style proof linked to the update digest.
6. The server verifies the proof and checks the update commitment.
7. Invalid or modified updates are rejected in the ZKP experiments.
8. The server averages the accepted client updates using FedAvg.
9. The updated global model is evaluated on the test dataset.
10. The process continues for the configured communication rounds.
Federated Averaging (FedAvg)
FedAvg combines local client model updates using a weighted average. The weight of each client is based on the number of training samples held by that client.
Client Configuration
Parameter	Value
Number of Clients	5
Communication Rounds	5
Local Epochs	1
Batch Size	32
Learning Rate	0.03
Client Participation	All clients
Data Distribution	Randomly partitioned training data


🔏 Phase A — Zero-Knowledge Proof (ZKP)
Schnorr-Style Proof for Client Update Verification
A Schnorr-style proof is implemented to demonstrate how a client can prove knowledge of a secret scalar associated with a commitment.

The client:
1. Computes a SHA-256 digest from its model update.
2. Maps the digest to a scalar in the demonstration group.
3. Creates a public commitment using the generator and secret scalar.
4. Generates a Schnorr proof using a random nonce and Fiat–Shamir challenge.
5. Sends the update and proof to the server.
The server:
1. Recomputes the Fiat–Shamir challenge.
2. Verifies the Schnorr equation.
3. Recomputes the update digest and checks that it matches the public commitment.
4. Applies a separate update-norm sanity check.
5. Rejects an update if verification or the sanity check fails.
ZKP Test
A deliberately modified client update is introduced during the first communication round. In ZKP experiments, the proof is created before the update is modified. The server should therefore detect that the received update no longer matches the commitment and reject it.
Important ZKP Limitation
The example uses a very small demonstration group (p = 23, q = 11) so the mathematics is easy to understand. These parameters are not cryptographically secure.

This implementation is a commitment-integrity demonstration. It is not a full zero-knowledge range proof or zero-knowledge proof of an L2-norm bound. The norm threshold is checked separately by the server and is not hidden inside a zero-knowledge proof.
🔐 Phase B — Oblivious Transfer (OT)
RSA-Based 1-out-of-N OT Demonstration
The project includes a textbook RSA-based 1-out-of-N OT demonstration.

The sender prepares a list of messages, and the receiver privately selects one message.
OT Workflow
1. The sender creates an RSA public/private key pair for the demonstration.
2. The sender creates a random offset for each message.
3. The receiver selects an index and creates a masked value using a random secret.
4. The sender derives a candidate key for each message.
5. The sender encrypts each message using AES-GCM with its candidate key.
6. The receiver uses the secret key material to decrypt the selected message.
OT Example
The server offers four model-slice descriptions:
- Model slice A: first-layer parameters
- Model slice B: second-layer parameters
- Model slice C: classifier parameters
- Model slice D: normalization parameters
The receiver selects one item. The OT demonstration returns the selected item and records the transfer time.
OT Privacy Goal
- Receiver privacy: The sender should not learn which item the receiver selected.
- Sender privacy: The receiver should learn only the selected item, not the unselected items.
Important OT Limitation
This is a compact educational RSA-OT construction with short demonstration key sizes. It is not a production-ready protocol and must not be used to protect real confidential information. A real deployment should use a vetted, formally reviewed OT implementation.

The OT operation demonstrates private selection alongside FL. In this prototype, the selected model-slice description does not change the FedAvg aggregation arithmetic.
🔀 Phase C — Experimental Scenarios
Three experimental scenarios are implemented.
1. Plain FedAvg
- Clients train local models.
- Client updates are aggregated using FedAvg.
- No ZKP verification or OT operation is performed.
- A deliberately modified update is included in the first round as an attack test; Plain FedAvg does not have the ZKP rejection mechanism.
2. FedAvg + ZKP
- Clients train local models.
- Each client creates a Schnorr-style proof tied to its update digest.
- The server verifies the proof and update commitment.
- The deliberately modified update should be rejected.
- Accepted updates are aggregated using FedAvg.
3. FedAvg + ZKP + OT
- Includes the ZKP verification process.
- Adds an RSA-based 1-out-of-N OT demonstration in each communication round.
- Records OT transfer time.
- Accepted client updates are aggregated using FedAvg.
🧠 Deep Learning Model
Multi-Layer Perceptron (MLP)
A small Multi-Layer Perceptron (MLP) is used for handwritten digit classification.

The model receives 64 pixel features and predicts one of the 10 digit classes.
Model Configuration
Parameter	Value
Model Architecture	MLP
Framework	PyTorch
Input Features	64
Hidden Layer	64 neurons
Activation Function	ReLU
Output Classes	10
Optimizer	SGD
Learning Rate	0.03
Loss Function	Cross Entropy


📊 Model Evaluation Metrics
The models are evaluated using the following classification metrics:
- Accuracy
- Precision (Macro)
- Precision (Weighted)
- Recall (Macro)
- Recall (Weighted)
- F1-score (Macro)
- F1-score (Weighted)
Cryptographic and Security Metrics
The project also records:
- Average ZKP Proof Generation Time (milliseconds)
- Average ZKP Verification Time (milliseconds)
- Average OT Transfer Time (milliseconds)
- Number of Injected Attacks
- Number of Rejected Updates
- Injected-Attack Rejection Rate
Note: The attack rejection rate is calculated from the deliberately injected attack test. It should not be interpreted as a general measure of detection accuracy against all possible malicious updates.
📈 Result Visualization
The project generates multiple figures to visualize and compare experimental performance.
Generated Performance Figures
- 📈 Test Accuracy by Federated Round
- 📈 Macro F1-score by Federated Round
- 📊 Final Classification Metrics Comparison
- 🛡️ Injected Attack Rejection Rate
- ⏱️ Average ZKP Proof and Verification Time
- 🔐 Average OT Transfer Time
The final comparison includes:
- Plain FedAvg
- FedAvg + ZKP
- FedAvg + ZKP + OT
Note: Actual evaluation scores and processing times depend on the training execution and runtime environment. Please refer to the generated CSV files for the actual experimental values.
⚙️ Technologies and Libraries
The following technologies and Python libraries are used:
Technology / Library	Purpose
Python	Programming Language
Google Colab	Execution Environment
PyTorch	Deep Learning and Federated Model
NumPy	Numerical Operations
Pandas	Data Processing and CSV Results
Matplotlib	Data Visualization
Scikit-learn	Dataset and Evaluation Metrics
Cryptography	AES-GCM Encryption for OT
hashlib	SHA-256 Hashing
secrets	Cryptographically Strong Random Values


🚀 How to Run the Project
The project is designed to run in Google Colab.
Step 1: Open Google Colab
Visit:

https://colab.research.google.com/

Create a new notebook.
Step 2: Select Runtime
Go to:

Runtime → Change runtime type

Select T4 GPU (recommended). CPU execution is also supported.
Step 3: Install Required Libraries
Run the following command in the first code cell:
!pip -q install torch scikit-learn matplotlib pandas cryptography
Step 4: Upload the Python Script
Upload assignment3_zkp_ot_federated_learning.py to Google Colab, or copy its complete contents into a notebook cell.
Step 5: Run the Project Code
Run the script from beginning to end.

The script will automatically:
1. Load the Scikit-learn Digits dataset.
2. Prepare the training and test data.
3. Create five simulated clients.
4. Run Plain FedAvg.
5. Run FedAvg + ZKP.
6. Run FedAvg + ZKP + OT.
7. Evaluate classification performance.
8. Measure proof, verification, and OT overhead.
9. Generate figures and CSV result files.
Step 6: Download Results
After successful execution, the following files will be available in the Colab working directory:
performance_comparison.png
classification_metrics.png
security_overhead.png
final_metrics.csv
plain_round_metrics.csv
zkp_round_metrics.csv
zkp_ot_round_metrics.csv
Open the Colab Files panel to download the generated results.
📁 Project Output Structure
After running the experiments, the project generates the following result files:
Assignment_3_ZKP_OT_FL/
│
├── assignment3_zkp_ot_federated_learning.py
├── README.md
├── digits_dataset.csv
│
└── results/
    ├── performance_comparison.png
    ├── classification_metrics.png
    ├── security_overhead.png
    ├── final_metrics.csv
    ├── plain_round_metrics.csv
    ├── zkp_round_metrics.csv
    └── zkp_ot_round_metrics.csv
The results/ folder is a suggested GitHub organization. Move the generated output files into this folder before pushing the project to GitHub.
🔒 Privacy and Security Considerations
This project demonstrates privacy-related cryptographic concepts in a simulated federated learning environment.
- Raw training examples are held in each simulated client's local DataLoader during local training.
- ZKP-style verification is used to detect an update that has changed after the client created its proof.
- OT demonstrates private selection of one item from a sender's list.
- The global test dataset is kept separate from client training data.
Important Limitations
- The implementation runs all clients in one Google Colab process; it is not a deployment across independent devices or institutions.
- The server receives individual model updates for FedAvg. Therefore, this prototype does not hide client updates from the server.
- No Differential Privacy, Secure Aggregation, or Homomorphic Encryption is implemented.
- The small Schnorr group is for demonstration only and is insecure.
- The update norm check is performed directly by the server; it is not a zero-knowledge norm proof.
- The RSA OT code is an educational construction and is not suitable for production use.
- The OT demonstration does not modify the model aggregation process.
These limitations should be considered when interpreting the privacy and security claims.
⚠️ Important Notes
- The project uses five simulated clients.
- The Digits dataset contains 10 classes.
- The MLP is trained locally by each client.
- FedAvg is used for global model aggregation.
- One deliberately modified update is introduced in the first round of each experiment.
- ZKP experiments should reject the modified update because it no longer matches the previously generated commitment.
- Plain FedAvg does not include this verification mechanism.
- OT transfer time includes the demonstration's RSA key generation, encryption, and decryption work.
- Timing values depend on the runtime hardware and execution environment.
- Actual classification scores must be taken from the generated result files; do not insert estimated values.
👨‍💻 Author
Project: Privacy-Preserving Federated Learning with ZKP and OT

Dataset: Scikit-learn Digits Dataset

Model: Multi-Layer Perceptron (MLP)

Federated Learning Algorithm: FedAvg

Cryptographic Demonstrations: Schnorr-style ZKP and RSA-based 1-out-of-N OT

Platform: Google Colab
⭐ Acknowledgement
This project is developed for academic and educational purposes to explore Federated Learning, Zero-Knowledge Proofs, Oblivious Transfer, and privacy-aware collaborative model training.

If you find this project useful, consider giving the repository a ⭐ on GitHub!
