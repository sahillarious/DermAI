# DermAI: Dermatological Image Classification with LLM Feedback 🩺🔬

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C.svg)](https://pytorch.org/)
[![Gradio](https://img.shields.io/badge/UI-Gradio-orange.svg)](https://gradio.app/)

DermAI is an ensemble diagnostic system for skin disease detection using the HAM10000 dataset. It integrates ResNet50, DenseNet121, VGG-19, and EfficientNet-B0 to classify seven lesion types with high precision. By combining ensemble learning with GPT-4, it provides grounded, natural language feedback via Gradio.

---

## 📌 Project Overview
Skin diseases affect millions globally, yet access to dermatologists remains limited. DermAI addresses this by:
* **High-Accuracy Classification:** Detecting 7 types of skin lesions using an ensemble of deep learning models.
* **Explainable AI:** Integrating LLMs to interpret classification results and provide context-aware diagnostic feedback.
* **Clinically Grounded:** Utilizing knowledge-based reasoning to ensure recommendations are safe and informative.

---

## 🛠️ Technical Architecture

### 1. Data Processing & Augmentation
* **Dataset:** Utilizes the **HAM10000** dataset, containing 10,015 dermatological images.
* **Class Imbalance:** Addressed severe imbalance (e.g., 6705 Melanocytic Nevi vs. 115 Dermatofibroma) using **SMOTE** (Synthetic Minority Over-sampling Technique) and custom class weighting.
* **Augmentation:** Implemented random rotations, horizontal/vertical flips, and normalization to improve model robustness.

### 2. Ensemble Transfer Learning

Instead of a single model, DermAI uses an ensemble of four state-of-the-art architectures to maximize stability and precision:
* **ResNet50:** Captures deep residual features.
* **DenseNet121:** Optimizes feature reuse through dense connections.
* **VGG-19:** Provides robust low-level feature extraction.
* **EfficientNet-B0:** Balances depth, width, and resolution for efficient scaling.

### 3. LLM Diagnostic Feedback
* **Integration:** Classification outputs are passed to a **GPT-4** prompt engine.
* **Contextual Analysis:** The LLM generates natural language feedback explaining the characteristics of the detected lesion and recommending next steps.
* **Deployment:** Hosted on a **Gradio** web interface for real-time image uploads and immediate diagnosis.

---

## 📊 Results & Performance
The ensemble approach significantly outperformed individual baseline models, particularly in detecting rare lesion types.

| Model | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- |
| **ResNet50 Baseline** | 0.88 | 0.87 | 0.87 |
| **DermAI Ensemble** | **0.94** | **0.93** | **0.93** |

---

## 🚀 Future Roadmap
* **Knowledge Graph Integration:** Incorporating **Neo4j** to ground LLM feedback in medical ontologies.
* **Mobile Deployment:** Optimizing models for edge devices to increase accessibility in remote areas.
* **Multi-Modal Data:** Integrating patient history and metadata (age, location of lesion) to improve diagnostic precision.

---

## 👥 Contributors
* **Sahil Shivaji Sawant** – Ensemble model building, SMOTE implementation, and LLM integration.
* **Meghna Trichur Saravana Shekhar** – Dataset preprocessing, baseline benchmarking, and Gradio deployment.

*Developed at the School of Engineering & Applied Sciences, University at Buffalo.*
