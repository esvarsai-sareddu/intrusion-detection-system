# AI-Based Intrusion Detection System (IDS)
### NARL Internship Project | Siddharth Institute of Engineering & Technology

---

## 📌 Project Overview
An AI-powered Intrusion Detection System that identifies malicious network activities using Machine Learning techniques on the NSL-KDD dataset obtained from Kaggle.

---

## 🎯 Objective
To classify network traffic as **Normal** or **Attack** using machine learning models, improving cybersecurity threat detection accuracy.

---

## 📊 Dataset
- **Name:** NSL-KDD Dataset
- **Source:** Kaggle
- **Train Records:** 1,25,973
- **Test Records:** 22,544
- **Features:** 41 network traffic attributes
- **Attack Types:** DoS, Probe, R2L, U2R

---

## Technologies Used
- Python 3
- Google Colab
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Imbalanced-learn (SMOTE)
- Matplotlib, Seaborn

---

## Methodology

### Step 1 — Data Preprocessing
- Loaded NSL-KDD dataset from Google Drive
- Mapped 23 attack labels into 5 categories
- Applied Label Encoding for categorical features
- Applied StandardScaler for feature scaling

### Step 2 — Model Training
Trained and compared 4 models:
| Model | Accuracy |
|---|---|
| Random Forest | 75.12% |
| SMOTE + Random Forest | 74.93% |
| XGBoost (Multi-class) | 75.74% |
| **XGBoost (Binary) ✅** | **80.42%** |

### Step 3 — Evaluation
- Confusion Matrix
- Precision, Recall, F1-Score
- Model Comparison Chart

---

## Results

**Best Model: XGBoost Binary Classification — 80.42% Accuracy**

| Metric | Attack | Normal |
|---|---|---|
| Precision | 97% | 70% |
| Recall | 68% | 97% |
| F1-Score | 80% | 81% |

---

## Confusion Matrix
![Confusion Matrix](confusion_matrix.png)

## Model Comparison
![Model Comparison](model_comparision.png)

---

## Key Findings
- XGBoost Binary Classification outperformed all other models
- R2L & U2R attacks are harder to detect due to class imbalance in training data
- SMOTE improved U2R detection but slightly reduced overall accuracy
- Binary classification simplifies the problem and improves overall accuracy

---

## Future Enhancements
- Real-time traffic capture using Scapy library
- Deep Learning models (LSTM, CNN) for better accuracy
- Integration with modern datasets (CICIDS2017)
- Deploy as a web-based security dashboard

---

## Author
**Sareddu Venkat Esvar Sai**  
B.Tech — Electronics & Communication Engineering  
Siddharth Institute of Engineering & Technology, Puttur  
NARL Internship 2026 — Cybersecurity Domain

---

## 📄 License
This project is for educational and research purposes only.
