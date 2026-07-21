# 🧠 Multi-Modal Gait Assessment for Post-Stroke Patient Identification

> An AI-powered healthcare project that classifies gait patterns of stroke survivors using Surface Electromyography (sEMG) signals and Deep Learning models.

---

## 📌 Overview

Stroke is one of the leading causes of long-term disability worldwide. Clinicians often rely on gait analysis to evaluate a patient's recovery, but traditional assessment methods are time-consuming, require specialized equipment, and involve manual interpretation.

This project automates gait assessment by analyzing **surface Electromyography (sEMG)** signals using multiple Deep Learning architectures to classify whether a person's gait is **Healthy** or **Post-Stroke**. The project is based on a publicly available clinical gait dataset and demonstrates how AI can assist healthcare professionals in faster and more accurate diagnosis. :contentReference[oaicite:0]{index=0}

---

# 🚨 Problem Statement

Current gait assessment techniques require expensive laboratory equipment and significant manual effort to process and interpret complex biomedical signals.

The objective of this project is to build an intelligent system capable of:

- Processing raw EMG signals
- Extracting meaningful muscle activation patterns
- Training Deep Learning models
- Automatically classifying gait as:
  - Healthy
  - Post-Stroke

This helps reduce analysis time while improving clinical decision-making. :contentReference[oaicite:1]{index=1}

---

# 💡 Proposed Solution

The system follows an end-to-end Machine Learning pipeline:

```
Raw C3D Files
       │
       ▼
Extract EMG Signals
       │
       ▼
Signal Pre-processing
(Rectification + Butterworth Low-pass Filter)
       │
       ▼
Muscle Activation Envelope
       │
       ▼
Window Segmentation
       │
       ▼
Train/Test Split
       │
       ▼
Deep Learning Models
(CNN | CNN-LSTM | Transformer)
       │
       ▼
Prediction
(Healthy / Stroke)
```

The system converts noisy biomedical signals into meaningful features before training multiple Deep Learning architectures for classification. 

---

# ⚙️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- SciPy
- Scikit-Learn
- Matplotlib
- ezc3d
- Jupyter Notebook

---

# 🧬 Dataset

The project uses a publicly available clinical gait dataset containing:

- 138 Healthy Subjects
- 50 Stroke Patients

Each sample includes:

- Surface EMG Signals
- Motion Capture Data
- Kinematic Information
- Clinical Labels

The project primarily utilizes the EMG modality for classification. :contentReference[oaicite:3]{index=3}

---

# 🔬 Methodology

## 1. Data Loading

- Read C3D files
- Extract six EMG channels
- Convert data into structured DataFrames

---

## 2. Signal Pre-processing

The raw EMG signals undergo several preprocessing steps:

- Rectification
- Low-pass Butterworth Filtering
- Noise Removal
- Active Region Detection
- Signal Clipping
- Window Segmentation (200 time steps)

This improves signal quality before training. :contentReference[oaicite:4]{index=4}

---

## 3. Model Development

Three Deep Learning architectures were implemented:

### 1️⃣ 1D CNN

Learns local temporal patterns from EMG signals.

---

### 2️⃣ CNN + LSTM

Combines CNN feature extraction with LSTM sequence learning.

---

### 3️⃣ Transformer

Uses Multi-Head Self-Attention to capture long-range dependencies in EMG sequences.

The Transformer achieved the highest overall performance. :contentReference[oaicite:5]{index=5}

---

# 📊 Results

| Model       | Test Accuracy |
|--------     |---------------|
| CNN         | 71.2%         |
| CNN-LSTM    | 69.5%         |
| Transformer | **88%** ✅   |

The Transformer architecture significantly outperformed the baseline CNN and CNN-LSTM models by effectively capturing temporal relationships across EMG signals. :contentReference[oaicite:6]{index=6}

---

# 🎯 Features

- Biomedical Signal Processing
- Automated EMG Analysis
- Deep Learning-based Classification
- Transformer Architecture
- Clinical Data Analysis
- Confusion Matrix Evaluation
- Precision, Recall & F1 Score
- Modular Pipeline

---

# 📁 Repository Structure

```
├── dataset/
├── notebooks/
├── preprocessing/
├── models/
│   ├── cnn.py
│   ├── cnn_lstm.py
│   └── transformer.py
├── results/
├── utils/
├── images/
└── README.md
```

---

# 👨‍💻 My Contribution (Suvajit Sinha)

As part of this team project, I contributed to both the technical implementation and project development.

### My key contributions include:

- Developed components of the EMG signal preprocessing pipeline.
- Implemented data extraction and preprocessing using Python libraries such as Pandas, NumPy, SciPy, and ezc3d.
- Assisted in preparing training datasets through segmentation and preprocessing.
- Contributed to designing and implementing Deep Learning models using TensorFlow/Keras.
- Participated in model training, testing, and performance evaluation.
- Generated visualizations including confusion matrices and performance metrics.
- Helped document the methodology, implementation details, and experimental analysis.

---

# 📈 Future Improvements

- Real-time gait prediction
- Mobile-based gait assessment
- Explainable AI (XAI)
- Multi-modal fusion using EMG + Motion Capture + Force Plate data
- Clinical deployment for rehabilitation centers

---

# 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- Biomedical Signal Processing
- Deep Learning
- Time-Series Analysis
- Transformer Architecture
- TensorFlow
- Scientific Data Processing
- Healthcare AI Applications

---

# 👥 Team

- Rohnit Prasad
- Anushka Arya
- Jatin Arora
- **Suvajit Sinha**
- Divyanshu Singh
- Yachna Shivali

---

# ⭐ If you found this project interesting, don't forget to star the repository!
