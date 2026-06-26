# 🫘 Klasifikasi Varietas Biji Kacang Menggunakan Artificial Neural Network

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Proyek Akhir Pengenalan Kecerdasan Komputasional — Kelompok 25**  
Program Studi Ilmu Komputer, Sekolah Ilmu Data, Matematika, dan Informatika  
Institut Pertanian Bogor (IPB University)

</div>

---

## 📄 Judul Proyek

**Artificial Neural Network-Based Classification of Bean Varieties Using Morphological Features**

---

## 👥 Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | Muhammad Wildan Hatami | — |
| 2 | Emi Purnawadi | — |
| 3 | M. Reyhan Hermawan | — |
| 4 | Hannan Azhari Batubara | — |
| 5 | Revandra Athaya Rizkika | — |

---

## 📌 Deskripsi Proyek

Varietas biji kacang kering memiliki karakteristik morfologi yang sangat mirip satu sama lain, sehingga proses identifikasi manual menjadi sulit dan tidak konsisten. Proyek ini mengimplementasikan **Artificial Neural Network (ANN)** untuk mengklasifikasikan **tujuh varietas biji kacang kering** berdasarkan **16 fitur morfologi** yang diekstraksi dari pengolahan citra.

### Tujuan
- Mengimplementasikan ANN untuk klasifikasi multikelas varietas biji kacang
- Melakukan preprocessing data yang tepat (standardisasi, class weighting, stratified split)
- Menganalisis pengaruh variasi arsitektur hidden layer terhadap performa model
- Mengevaluasi kinerja model menggunakan berbagai metrik (accuracy, precision, recall, F1-score, confusion matrix)

---

## 📊 Dataset

**Dry Bean Dataset** — UCI Machine Learning Repository  
🔗 https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

| Properti | Detail |
|----------|--------|
| Jumlah Sampel | 13.611 (setelah preprocessing: 13.543) |
| Jumlah Fitur | 16 fitur morfologi numerik |
| Kelas Target | 7 varietas biji kacang |
| Missing Value | Tidak ada |
| Data Duplikat | 68 (dihapus) |

### Varietas Biji Kacang (7 Kelas)
`BARBUNYA` • `BOMBAY` • `CALI` • `DERMASON` • `HOROZ` • `SEKER` • `SIRA`

### Fitur Morfologi (16 Fitur)
Fitur meliputi dimensi geometris (area, perimeter, panjang sumbu utama & minor) dan karakteristik bentuk (kebulatan/roundness, kekompakan/compactness, AspectRatio, dll.)

---

## 🏗️ Metodologi

### 1. Eksplorasi Data (EDA)
- Analisis distribusi kelas, tipe data, statistik deskriptif
- Identifikasi missing value dan data duplikat

### 2. Preprocessing
| Tahap | Keterangan |
|-------|------------|
| Hapus duplikat | 68 data duplikat dihapus |
| Encoding target | Label kategorikal → numerik |
| Stratified split | Training 64% / Validation 16% / Testing 20% |
| StandardScaler | Standardisasi fitur (fit dari data training) |
| Class Weighting | Mengatasi ketidakseimbangan distribusi kelas |

### 3. Arsitektur Model ANN

Model dibangun menggunakan **Keras Sequential API** dengan 3 variasi arsitektur:

| Model | Hidden Layers | Neurons | Aktivasi |
|-------|--------------|---------|----------|
| Model 1 | 1 hidden layer | 64 | ReLU |
| Model 2 | 2 hidden layers | 128, 64 | ReLU |
| Model 3 | 3 hidden layers | **128, 64, 32** | ReLU |

- **Output layer**: 7 neuron + fungsi aktivasi **Softmax**
- **Optimizer**: Adam
- **Loss function**: Sparse Categorical Crossentropy
- **Batch size**: 32 | **Max epoch**: 100
- **Early Stopping**: patience = 10 epoch (restore best weights)

### 4. Evaluasi
- Accuracy, Precision (weighted), Recall (weighted), F1-score (weighted & macro)
- Confusion matrix, Classification report

---

## 📈 Hasil Eksperimen

### Perbandingan Performa Model (Data Testing — 2.709 sampel)

| Model | Test Loss | Accuracy | Macro F1-score |
|-------|-----------|----------|----------------|
| Model 1 | — | >92% | — |
| Model 2 | — | >92% | — |
| **Model 3** ⭐ | **0.2062** | **~94%** | **93.42%** |

**Model 3 (3 hidden layers: 128-64-32) memberikan performa terbaik.**

### Performa Per Kelas (Model 3)
| Kelas | Precision | Recall | F1-score |
|-------|-----------|--------|----------|
| BOMBAY | 100% | 100% | 100% |
| CALI | Tinggi | Tinggi | Tinggi |
| BARBUNYA | Tinggi | Tinggi | Tinggi |
| HOROZ | Tinggi | Tinggi | Tinggi |
| SEKER | Tinggi | Tinggi | Tinggi |
| DERMASON | — | — | — |
| SIRA | — | — | **86.77%** (terendah) |

> ⚠️ Kesalahan terbanyak terjadi antara **SIRA** dan **DERMASON** (48 sampel SIRA diprediksi sebagai DERMASON dan sebaliknya), mengindikasikan kemiripan morfologi yang tinggi antara keduanya.

---

## 🛠️ Tech Stack

| Library | Kegunaan |
|---------|----------|
| `TensorFlow / Keras` | Membangun dan melatih model ANN |
| `Scikit-learn` | Preprocessing, evaluasi, class weight |
| `Pandas` | Manipulasi dan eksplorasi data |
| `NumPy` | Komputasi numerik |
| `Matplotlib / Seaborn` | Visualisasi data dan hasil |

---

## 🚀 Cara Menjalankan

### Prasyarat
```bash
pip install tensorflow scikit-learn pandas numpy matplotlib seaborn openpyxl
```

### Menjalankan Notebook
1. Clone repositori ini:
   ```bash
   git clone https://github.com/wildanhatami/dry-bean-classification-ann.git
   cd dry-bean-classification-ann
   ```
2. Unduh dataset dari UCI dan letakkan di folder `data/`:  
   🔗 https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
3. Buka dan jalankan notebook:
   ```bash
   jupyter notebook notebooks/dry_bean_classification_ann.ipynb
   ```
4. Atau buka di Google Colab:  
   🔗 https://colab.research.google.com/drive/1aQUD888x2xJv18eZ3X5FBnq4-0N1Gqfs?usp=sharing

---

## 📁 Struktur Repositori

```
📦 dry-bean-classification-ann/
├── 📓 notebooks/
│   └── dry_bean_classification_ann.ipynb   # Notebook utama (EDA, training, evaluasi)
├── 📄 docs/
│   └── Laporan Akhir PKK - Klasifikasi Biji Kacang (Kelompok 25).docx
├── 🚫 .gitignore
└── 📖 README.md
```

> **Catatan:** Dataset tidak disertakan dalam repositori. Unduh secara mandiri dari [UCI ML Repository](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset) dan tempatkan di folder `data/` (sudah di-ignore oleh `.gitignore`).

---

## 🔍 Temuan & Keterbatasan

### Temuan Utama
- ANN mampu mengklasifikasikan 7 varietas biji kacang dengan **akurasi >92%** pada semua model
- Arsitektur yang lebih kompleks (3 hidden layers) memberikan performa terbaik, namun selisih dengan model sederhana sangat kecil
- Class weighting membantu meningkatkan performa pada kelas minoritas
- Varietas **BOMBAY** paling mudah dikenali (F1 = 100%), sedangkan **SIRA** paling sulit (F1 = 86.77%)

### Keterbatasan
- Pemilihan model terbaik dilakukan berdasarkan data testing (seharusnya hanya validation set)
- Hyperparameter belum dioptimasi secara mendalam
- Adanya indikasi **overfitting ringan** pada epoch akhir

### Saran Pengembangan
- Optimasi hyperparameter (learning rate, jumlah neuron, batch size)
- Penerapan regularisasi (Dropout, L2)
- Perbandingan dengan metode lain (SVM, Random Forest, XGBoost)
- Penggunaan CNN dengan data citra asli

---

## 📚 Referensi

1. Dry Bean Dataset. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C50S4B
2. Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*. MIT Press.
3. Kingma, D. P., & Ba, J. (2015). Adam: A method for stochastic optimization. *ICLR*.
4. Köklü, M., & Özkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture*, 174, 105507.
5. Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *JMLR*, 12, 2825–2830.

---

<div align="center">
  <sub>Proyek Akhir PKK — Kelompok 25 | IPB University 2026</sub>
</div>
