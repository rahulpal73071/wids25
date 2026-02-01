🔐 Blockchain-Integrated Fraud Detection System

A decentralized fraud detection dApp that fuses Machine Learning with Blockchain technology to identify and immutably record fraudulent Ethereum transactions.

This system not only predicts whether a transaction is fraudulent but also stores the prediction permanently on the Ethereum blockchain, ensuring transparency, trust, and tamper-proof auditability.

🚀 Project Overview

The application analyzes Ethereum transaction data using a Random Forest classifier to classify transactions as:

✅ Legitimate

❌ Fraudulent (Error)

To prevent post-prediction manipulation, the system records:

A hash of the transaction data

The fraud prediction result

on the Ethereum blockchain via a custom Solidity smart contract.

✨ Key Highlights
🤖 Machine Learning

Random Forest model trained on Ethereum transaction datasets

Efficient handling of high-dimensional transaction features

Includes PCA from scratch (academic implementation)

⛓ Blockchain Integration

Custom Solidity smart contract for fraud record storage

Immutable on-chain registry of predictions

Deployed and tested using Ganache local testnet

🔒 Security & Transparency

Fraud detection history cannot be altered once recorded

Ensures trust between off-chain ML predictions and on-chain storage

⚡ Backend API

FastAPI-based REST service

Accepts transaction data and triggers blockchain writes

Clean API schema using Pydantic models

🧠 System Architecture (High Level)
User Transaction
       ↓
Machine Learning Model (Random Forest)
       ↓
Fraud Prediction
       ↓
Transaction Hash + Prediction
       ↓
Ethereum Smart Contract (Immutable Storage)

🛠 Tech Stack
Programming Languages

Python 3.x

Solidity (v0.8.0)

Machine Learning

Scikit-learn

Pandas

NumPy

Backend

FastAPI

Uvicorn

Pydantic

Blockchain

Web3.py

Ganache (Local Ethereum Testnet)

Remix IDE

📂 Project Structure
/
├── backend/
│   ├── data/                 # Ethereum transaction dataset
│   ├── models/               # Trained ML models (.pkl)
│   ├── train_model.py        # Model training & serialization
│   └── main.py               # FastAPI fraud detection service
│
├── blockchain/
│   └── FraudRegistry.sol     # Solidity smart contract
│
├── assignments/
│   └── week1_pca/
│       └── pca_scratch.py    # PCA implemented from scratch
│
├── requirements.txt          # Python dependencies
└── README.md                 # Project documentation

🧪 Machine Learning Workflow

Load Ethereum transaction dataset

Apply preprocessing and feature selection

Train Random Forest classifier

Save trained model for inference

Perform real-time fraud prediction via API

📦 Blockchain Workflow

Generate hash of transaction data

Predict fraud status off-chain

Send hash + prediction to smart contract

Store record immutably on Ethereum

📚 Academic Component

Custom PCA implementation written completely from scratch

Demonstrates understanding of:

Covariance matrix

Eigenvalues & eigenvectors

Dimensionality reduction without libraries

🎯 Use Cases

Ethereum fraud analysis systems

Financial compliance and auditing

Secure ML result verification

Academic blockchain + ML integration projects

🧩 Future Improvements

Deploy smart contract on public testnets (Sepolia / Goerli)

Add real-time transaction streaming

Improve model accuracy with deep learning

Frontend dashboard for visualization
