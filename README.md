<div align="center">

# 🛡️ IoT Cyberattack Detection

### Machine Learning vs. Deep Learning on the RT-IoT2022 dataset

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-best%20model-2E8B57)
![XGBoost](https://img.shields.io/badge/XGBoost-boosting-189AB4)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)

**🏆 Best binary F1: `0.9991` &nbsp;|&nbsp; 🎯 Best multiclass macro-F1: `0.9519` (LightGBM)**

</div>

---

## 📑 Table of Contents

- [📖 About](#-about)
- [✨ Highlights](#-highlights)
- [🗂️ Dataset](#️-dataset)
- [🔄 Pipeline](#-pipeline)
- [🤖 Models](#-models)
- [📊 Results](#-results)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Getting Started](#-getting-started)
- [⚠️ Limitations & Future Work](#️-limitations--future-work)
- [📚 Reference](#-reference)
- [👤 Author](#-author)

---

## 📖 About

IoT devices are everywhere, and many of them have weak security. This project detects cyberattacks in IoT networks by analysing **network-flow features** with machine learning and deep learning.

It is the full experimental pipeline of my master's thesis:

> 🎓 *"Primjena dubokog učenja u detekciji kibernetičkih napada u IoT mrežama"*
> *(Application of Deep Learning in Cyberattack Detection in IoT Networks)*
> Data Science and Engineering, University of Mostar (FPMOZ), 2026
> 👨‍🏫 Supervisor: doc. dr. sc. Emil Brajković

**Research question:** can multilayer perceptrons (MLPs) beat tree-based models at classifying IoT network traffic?

---

## ✨ Highlights

- 🎯 **Two tasks:** binary (normal vs. attack) and 12-class (exact traffic / attack type)
- 🧪 **Six models** compared under identical splits and one shared evaluation protocol
- 🔒 **Leakage-safe pipeline:** encoder, scaler and feature selection fitted on the training split only
- ⚖️ **Imbalance-aware evaluation:** the dataset is ~77% one class, so I report balanced accuracy, macro-F1, ROC-AUC and PR-AUC, not just accuracy
- 🎚️ **Validation-tuned thresholds** for the binary task; the test set is used only once, at the end
- 🔁 **5-fold stratified cross-validation** to confirm model stability

---

## 🗂️ Dataset

**RT-IoT2022** (Sharmila & Nagapadma, 2023): network-flow records from a real-time IoT testbed. Available from the UCI Machine Learning Repository; a copy is in `data/raw/RT_IOT2022.csv`.

- 📦 **123,117** records, **85** columns
- 🏷️ **12** classes: 3 normal 🟢 and 9 attack 🔴

| Class | Type | Records |
|---|:---:|---:|
| DOS_SYN_Hping | 🔴 Attack | 94,659 |
| Thing_Speak | 🟢 Normal | 8,108 |
| ARP_poisioning | 🔴 Attack | 7,750 |
| MQTT_Publish | 🟢 Normal | 4,146 |
| NMAP_UDP_SCAN | 🔴 Attack | 2,590 |
| NMAP_XMAS_TREE_SCAN | 🔴 Attack | 2,010 |
| NMAP_OS_DETECTION | 🔴 Attack | 2,000 |
| NMAP_TCP_scan | 🔴 Attack | 1,002 |
| DDOS_Slowloris | 🔴 Attack | 534 |
| Wipro_bulb | 🟢 Normal | 253 |
| Metasploit_Brute_Force_SSH | 🔴 Attack | 37 |
| NMAP_FIN_SCAN | 🔴 Attack | 28 |

> 💡 The heavy class imbalance and a few extremely rare classes are the main reason the multiclass task is so much harder than the binary one.

![Class imbalance](notebooks/Graphs/class_imbalance.png)

---

## 🔄 Pipeline

Six sequential notebooks in `notebooks/`:

| # | Notebook | What it does |
|:-:|---|---|
| 1️⃣ | `01_EDA.ipynb` | 🔍 Data quality, class distribution, violin plots, IQR outliers, correlations |
| 2️⃣ | `02_Preprocessing.ipynb` | 🧹 Task definition, feature removal, stratified split, encoding, scaling |
| 3️⃣ | `03_ML_Training.ipynb` | 🌲 Random Forest, LightGBM, XGBoost, threshold selection, cross-validation |
| 4️⃣ | `04_ML_Evaluation.ipynb` | 📈 Test evaluation of tree models, confusion matrices, feature importance |
| 5️⃣ | `05_Neural_Network_Training.ipynb` | 🧠 Basic, Regularized and Large MLPs (binary + multiclass) |
| 6️⃣ | `06_Neural_Network_Evaluation.ipynb` | 🏁 Test evaluation of MLPs, per-class analysis, final comparison |

### 🧹 Preprocessing steps

- 🗑️ Dropped the record ID (`no`), ports (`id.orig_p`, `id.resp_p`) and the constant feature `bwd_URG_flag_count`, so models learn *behaviour*, not identifiers
- 🔗 Removed highly correlated features (|r| > 0.95), selected on the training split only
- 🔤 One-hot encoded `proto` and `service`
- 📏 Scaled with `RobustScaler` (robust to outliers found in EDA)
- ✂️ Stratified **70 / 15 / 15** train / validation / test split → **67** (binary) and **71** (multiclass) input features
- 💾 Encoders, scalers and feature lists saved in `data/processed/` for consistent reuse

---

## 🤖 Models

| Model | Key settings |
|---|---|
| 🌲 **Random Forest** | 300 trees, `min_samples_leaf=2`, `class_weight="balanced"` |
| ⚡ **LightGBM** | 500 trees, lr 0.05, subsample/colsample 0.8. Binary: 63 leaves + balanced weights. Multiclass: 31 leaves, max depth 8, `min_child_samples` 20, L2 = 1.0, no class weights |
| 🚀 **XGBoost** | 300 trees, lr 0.05, max depth 6, subsample/colsample 0.8, sample weights |
| 🧠 **Basic MLP** | Dense 128 → 64 (ReLU), dropout 0.30 / 0.20 |
| 🧠 **Regularized MLP** | Dense 128 → 64 → 32 (ReLU, He init), L2 = 1e-5, dropout 0.25 / 0.20 / 0.10 |
| 🧠 **Large MLP** | Dense 256 → 128 → 64 → 32 (ReLU) with dropout |

🛠️ **MLP training:** Adam (lr = 5e-4), batch size 256, up to 200 epochs, `EarlyStopping` (patience 12), `ModelCheckpoint` on validation loss, class weights for imbalance.

---

## 📊 Results

All numbers are from the **held-out test set** (18,468 flows).

### 🔵 Binary classification (normal vs. attack)

| Model | Accuracy | Balanced Acc. | F1 | ROC-AUC |
|---|:---:|:---:|:---:|:---:|
| 🥇 **LightGBM** | **0.9984** | **0.9937** | **0.9991** | 0.99996 |
| 🥈 XGBoost | 0.9983 | 0.9927 | 0.9990 | 0.99995 |
| 🥉 Random Forest | 0.9978 | 0.9893 | 0.9988 | 0.99994 |
| Basic MLP | 0.9657 | 0.9776 | 0.9806 | 0.9834 |
| Large MLP | 0.9650 | 0.9767 | 0.9801 | 0.9798 |
| Regularized MLP | 0.9610 | 0.9750 | 0.9778 | 0.9835 |

✅ LightGBM made only **29 errors** out of 18,468 test flows (23 false positives, 6 false negatives).
🔁 5-fold CV confirmed stability: LightGBM F1 = 0.9984 ± 0.0001.

![Binary model comparison](models/ml/evaluation/figures/binary_model_comparison.png)

### 🟣 Multiclass classification (12 classes)

| Model | Accuracy | Balanced Acc. | Macro-F1 |
|---|:---:|:---:|:---:|
| 🥇 **LightGBM** | 0.9973 | 0.9673 | **0.9519** |
| 🥈 Random Forest | 0.9972 | 0.9696 | 0.9451 |
| 🥉 XGBoost | 0.9970 | 0.9697 | 0.9340 |
| Basic MLP | 0.9314 | 0.7033 | 0.6769 |
| Large MLP | 0.9661 | 0.7309 | 0.6756 |
| Regularized MLP | 0.9107 | 0.4696 | 0.3929 |

⚠️ Accuracy hides the real difficulty: the MLPs reach 91–97% accuracy, but macro-F1 collapses because they fail on rare classes such as `Metasploit_Brute_Force_SSH`, `NMAP_FIN_SCAN`, `DDOS_Slowloris` and `Wipro_bulb`.

![Per-class F1](models/ml/evaluation/figures/multiclass_per_class_f1.png)

### 💡 Key takeaways

1. 🌲 Tree-based models clearly beat the tested MLPs on tabular flow features, in both tasks.
2. 📉 The gap grows with imbalance and class count: ~0.02 binary F1 vs. ~0.27 multiclass macro-F1.
3. ⚖️ Accuracy alone is misleading here; imbalance-aware metrics are essential.

---

## 📁 Repository Structure

```
📦 IoT-Cyberattack-Detection
├── 📂 data/
│   ├── raw/                 # RT_IOT2022.csv
│   └── processed/           # splits (binary + multiclass), encoders, scalers
├── 📂 notebooks/            # 01–06 pipeline notebooks + Graphs/ (EDA figures)
├── 📂 models/
│   ├── ml/                  # RF, LightGBM, XGBoost (.joblib), thresholds, reports, figures
│   └── neural_networks/     # MLPs (.keras), binary + multiclass
└── 📂 results/
    └── neural_networks/     # histories, thresholds, predictions, confusion matrices
```

---

## 🚀 Getting Started

```bash
# 1️⃣ Clone
git clone https://github.com/Kico611/IoT-Cyberattack-Detection.git
cd IoT-Cyberattack-Detection

# 2️⃣ Create environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3️⃣ Install dependencies
pip install numpy pandas scikit-learn xgboost lightgbm tensorflow \
            matplotlib seaborn scipy joblib jupyter

# 4️⃣ Launch
jupyter notebook
```

▶️ Run notebooks `01` → `06` in order. Processed data and trained models are already included, so you can jump straight to the evaluation notebooks (`04`, `06`).

---

## ⚠️ Limitations & Future Work

- 🔀 Splits are random at flow level, so flows from the same session may land in different splits and estimates may be optimistic. A scenario- or time-based split would be stricter.
- 🌍 Results come from a single dataset and testbed; cross-dataset validation is needed.
- 🔭 Next steps: sequence/attention models, resampling (e.g. SMOTE), cost-sensitive losses for rare classes.

---

## 📚 Reference

Sharmila, B. S., & Nagapadma, R. (2023). *Quantized autoencoder (QAE) intrusion detection system for anomaly detection in resource-constrained IoT devices using RT-IoT2022 dataset.* Cybersecurity, 6, 41. DOI: [10.1186/s42400-023-00178-5](https://doi.org/10.1186/s42400-023-00178-5)

---

## 👤 Author

**Kristijan Balić**
🎓 Data Science and Engineering, University of Mostar
🐙 GitHub: [@Kico611](https://github.com/Kico611)

<div align="center">⭐ If you find this project useful, consider giving it a star! ⭐</div>
