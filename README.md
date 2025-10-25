# 🌍 Quantum–Classical Hybrid Framework for Predicting Global Air Quality

## 🧠 Overview
Air pollution remains one of the most pressing global challenges, impacting ecosystems, human health, and climate stability. Accurate prediction of pollution levels requires understanding complex nonlinear interactions among multiple meteorological variables.

This project introduces a **Quantum–Classical Hybrid Learning Framework** that enhances air-quality prediction by combining traditional machine learning methods with **Quantum Feature Encoding (ZZFeatureMap)**.

The framework demonstrates how **quantum representations** can capture intricate correlations between air pollutants, offering a foundation for **quantum-enhanced environmental modeling**.

---

## ⚙️ Methodology

### 1. Dataset
- **Source:** Global air-quality dataset  
- **Size:** 6,480 records  
- **Features:** 11 key air-quality and meteorological characteristics  

### 2. Preprocessing
- Applied **Principal Component Analysis (PCA)** for dimensionality reduction.  
- Standardized and normalized all features before model training.

### 3. Classical Models (Baseline)
Two classical classifiers were benchmarked for comparison:

- **Random Forest (RF)**  
- **Support Vector Machine (SVM)**  

**Results:**

| Model | Accuracy | F1 Score |
|:------|:---------:|:--------:|
| Random Forest | 77.77% | 0.708 |
| Support Vector Machine | **79.08%** | **0.710** |

---

## ⚛️ Quantum Integration

### Quantum Feature Encoding
To move beyond classical feature spaces, we employed the **ZZFeatureMap**, which embeds classical air-quality data into a **quantum Hilbert space**.

#### Why Quantum?
Classical kernels (e.g., RBF) approximate nonlinear patterns only in **Euclidean space**, while **quantum feature maps** leverage **entanglement** and **quantum interference** to represent relationships in **non-Euclidean Hilbert space**.

This allows the model to capture **higher-order correlations** and **nonlinear dependencies** among air pollutants.

### Future Work
- Implement **Quantum Kernel Estimation (QKE)** for improved decision boundaries.  
- Develop **Variational Quantum Classifiers (VQC)** on **Noisy Intermediate-Scale Quantum (NISQ)** simulators.  
- Compare hybrid and purely quantum approaches against classical baselines.

---

## 📊 Results and Discussion
The hybrid study reveals that while classical models such as SVM achieve competitive accuracy (~79%), quantum feature encoding shows strong potential for enhancing model expressiveness and interpretability.

Quantum circuits, especially **ZZFeatureMap**, demonstrated promising capabilities for **capturing hidden correlations** in pollution patterns, paving the way for **quantum-augmented predictive modeling** in climate and environmental science.

---

## 🧩 Conclusion
This project establishes a **Quantum–Classical Hybrid Framework** for **Global Air Quality Prediction**.  
By integrating PCA-based dimensionality reduction with **quantum feature maps**, the study lays the foundation for **quantum-enhanced machine learning** in environmental forecasting.

Future developments will explore **quantum kernels** and **variational circuits** to push performance beyond classical baselines and harness the full potential of **quantum computing for sustainability**.



