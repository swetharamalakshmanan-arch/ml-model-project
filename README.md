README – CICIDS Intrusion Detection Project
Overview

This project uses the CICIDS (Canadian Institute for Cybersecurity Intrusion Detection System) datasets to build and evaluate network intrusion detection models. The CICIDS datasets (2017, 2018, etc.) contain realistic, labeled network traffic including both benign activity and multiple attack types such as DDoS, Brute Force, Botnet, Port Scanning, and more.

The goal of this project is to:

Preprocess the CICIDS dataset

Extract meaningful features

Train machine-learning / deep-learning models

Detect malicious network traffic

Evaluate system performance

Datasets Used

The CICIDS datasets provide:

PCAP files – raw packet captures

CSV files – processed traffic flows with labels

Attack categories, such as:

Brute Force

DDoS/DOS

Port Scan

SQL Injection

Botnet

Web Attacks

Infiltration

Project Structure
project/
│
├── data/                     # CICIDS dataset CSV files
├── notebooks/                # Jupyter notebooks for analysis
├── src/
│   ├── preprocessing.py      # Cleaning & feature engineering
│   ├── model.py              # ML/DL training scripts
│   └── evaluation.py         # Metrics & visualization
│
├── models/                   # Saved trained models
├── results/                  # Graphs, reports, confusion matrices
└── README.md                 # Project documentation

Installation
git clone <your-repo-url>
cd <project>
pip install -r requirements.txt


Typical requirements:

pandas
numpy
scikit-learn
matplotlib
seaborn
tensorflow or pytorch

Usage
1. Preprocess the Dataset
python src/preprocessing.py --input data/ --output data/processed.csv

2. Train a Model
python src/model.py --data data/processed.csv --model random_forest

3. Evaluate
python src/evaluation.py --model models/rf.pkl --data data/test.csv

Features

Automatic dataset cleaning

Handling missing/infinite values

Label encoding

Train/test split

Multiple model options (RF, XGBoost, CNN, LSTM, etc.)

Visualizations (ROC, confusion matrix, feature importance)

Results

Evaluation is done using:

Accuracy

Precision, Recall, F1-Score

Confusion Matrix

ROC/AUC

Per-attack performance

References

Canadian Institute for Cybersecurity (CIC) – IDS Datasets
