# 🧠 Transparent Intrusion Detection via Explainable LSTM–HMM Hybrid  
**An Explainable AI (XAI) Approach for Cyber Threat Detection**

![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![DeepLearning](https://img.shields.io/badge/Model-LSTM--HMM-purple)
![ExplainableAI](https://img.shields.io/badge/Explainability-SHAP%20%7C%20LIME-orange)
![Status](https://img.shields.io/badge/Status-Research%20In%20Progress-brightgreen)

---

## 🧩 Project Overview  

This repository contains the implementation of an **Explainable Intrusion Detection System (IDS)** that combines the strengths of **Long Short-Term Memory (LSTM)** networks and **Hidden Markov Models (HMM)** to detect and explain malicious network activities.  
The goal of this work is to enhance both the **accuracy** and **interpretability** of deep learning–based IDS models through **Explainable AI (XAI)** techniques such as **SHAP (SHapley Additive Explanations)** and **LIME (Local Interpretable Model-agnostic Explanations)**.

---

## 📜 Research Context  

Intrusion Detection Systems (IDS) are crucial in safeguarding networks against ever-evolving cyber threats.  
While deep learning architectures like LSTMs can capture temporal dependencies in network traffic, their **black-box nature** often limits trust and adoption in security-critical domains.  
This work bridges that gap by introducing an **LSTM–HMM hybrid** architecture enhanced with **post-hoc interpretability methods** to provide transparent insights into how models make predictions — helping analysts, researchers, and organizations better understand and act upon alerts.

---

## 🧠 Abstract  

This project presents a novel **Explainable LSTM–HMM hybrid framework** for intrusion detection, integrating temporal modeling capabilities of LSTMs with probabilistic state modeling using HMMs.  
The proposed system is evaluated on encrypted and non-encrypted network traffic data and interpreted using **SHAP** and **LIME**.  
The results demonstrate that combining temporal and probabilistic learning improves both detection accuracy and interpretability, enabling **transparent AI-driven cybersecurity systems**.

---

## ⚙️ Methodology  

1. **Dataset:**  
   - CIC-Darknet2020 dataset, comprising encrypted VPN/Tor and non-encrypted traffic flows.  

2. **Data Preprocessing:**  
   - Cleaning and handling of missing values.  
   - Feature selection and normalization for balanced learning.  
   - Temporal windowing for sequential modeling.  

3. **Model Architecture:**  
   - Two stacked **LSTM layers** for capturing long-term dependencies.  
   - A **Hidden Markov Model (HMM)** layer for modeling latent state transitions.  
   - A **Softmax classifier** for final multi-class intrusion classification.  

4. **Explainability Layer:**  
   - **SHAP:** Global feature importance across the dataset.  
   - **LIME:** Instance-specific temporal feature contribution visualization.  

5. **Evaluation Metrics:**  
   - Accuracy, Precision, Recall, F1-Score, and ROC-AUC.  

---

## 📊 Experimental Results  

| Metric | Value |
|--------|--------|
| Accuracy | **99.17%** |
| Precision | **98.24%** |
| Recall | **98.23%** |
| F1-Score | **98.24%** |

**Key Findings:**  
- The **LSTM–HMM hybrid** significantly outperformed standalone LSTM and CNN-based baselines.  
- The inclusion of **SHAP and LIME** enabled transparent analysis of feature impact, revealing meaningful correlations between flow duration, packet inter-arrival times, and encryption protocols.  

---

## 🔍 Explainability and Visualization  

- **SHAP (Global Explanation):**  
  Visualizes the overall influence of each feature on model predictions, helping identify high-impact attributes like flow duration, total backward packets, and average packet size.  

- **LIME (Local Explanation):**  
  Provides instance-level explanations, highlighting which input features contributed most to a specific classification decision.  

These interpretability modules enhance **analyst trust** and make the AI model’s decision-making **auditable** and **actionable**.

---

## 🧰 Technologies and Tools  

| Category | Tools / Libraries |
|-----------|-------------------|
| Programming | Python 3.11 |
| Deep Learning | TensorFlow, Keras |
| Probabilistic Modeling | hmmlearn |
| Explainability | SHAP, LIME |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Notebook Environment | Jupyter |

---

## 🚀 Getting Started  

### Installation  
```bash
git clone https://github.com/VansikaJ/XAI-LSTM-HMM-IDS.git
cd XAI-LSTM-HMM-IDS
pip install -r requirements.txt
