# Fall Detection using Decision Tree (CART)

Klasifikasi aktivitas jatuh menggunakan sensor accelerometer dan gyroscope dengan metode **Leave-One-Subject-Out (LOSO) Cross-Validation** dan **Decision Tree (CART)**.

---

## Struktur Project

```
fall-detection/
├── dataset/
│   ├── subject_1.csv
│   ├── subject_2.csv
│   ├── subject_3.csv
│   ├── subject_4.csv
│   └── readme.txt
├── fall-detection.ipynb
├── report.md
└── README.md
```

---

## Dataset

Data direkam dari **4 subjek** menggunakan sensor IMU yang dipasang di **dada (chest)** dan **paha (thigh)**.

### Kolom Data

| Kolom | Deskripsi |
|-------|-----------|
| `ch_accel_x/y/z` | Accelerometer dada — sumbu X, Y, Z |
| `ch_gyro_x/y/z` | Gyroscope dada — sumbu X, Y, Z |
| `th_accel_x/y/z` | Accelerometer paha — sumbu X, Y, Z |
| `th_gyro_x/y/z` | Gyroscope paha — sumbu X, Y, Z |
| `annotation_1` | Label level 1 (3 kelas) |
| `annotation_2` | Label level 2 (14 kelas) |

### Annotation 1 — Label Kasar

| Nilai | Label |
|-------|-------|
| 0 | ADL (Activities of Daily Living) |
| 1 | Fall |
| 2 | Near Fall |

### Annotation 2 — Label Detail

| Nilai | Label |
|-------|-------|
| 0 | Unspecified activities |
| 1 | Standing |
| 2 | Fall forward |
| 3 | Lying |
| 4 | Sitting on a bed |
| 5 | Sitting on a chair |
| 6 | Fall backward |
| 7 | Near fall |
| 8 | Walking |
| 9 | Crouching |
| 10 | Fall right |
| 11 | Fall left |
| 12 | Real fall forward |
| 13 | Real fall backward |
| 15 | Ascending and Descending a staircase |

---

## Instalasi

```bash
pip install pandas numpy scikit-learn imbalanced-learn
```

---

## Cara Menjalankan

Buka dan jalankan `fall-detection.ipynb` secara berurutan:

### 1. Library Preparation
Instalasi dependency yang dibutuhkan.

### 2. Config & Parameters
Konfigurasi parameter utama:
```python
SAMPLING_RATE  = 100   # Hz
WINDOW_SECONDS = 4     # detik per segmen
WINDOW_SIZE    = 400   # sampel per segmen
```

### 3. Load Data
Membaca semua CSV dari folder `dataset/` ke dalam `subject_data[sid]`.

### 4. Segmentation
Membagi data time-series menjadi window tetap tanpa overlap. Label tiap window ditentukan dengan **majority vote**.

### 5. Feature Extraction
Mengekstrak fitur statistik dari tiap segmen:
- Mean accelerometer X, Y, Z (chest)
- Mean magnitude accelerometer (chest)

### 6. Hyperparameter Tuning & LOSO Cross-Validation
- **GridSearchCV** digunakan untuk mencari hyperparameter terbaik
- **LOSO**: tiap fold menggunakan 1 subjek sebagai test, 3 subjek lainnya sebagai train
- Evaluasi menggunakan `precision`, `recall`, dan `f1_weighted`

```
Search space:
  criterion         : gini, entropy
  max_depth         : 3–19
  min_samples_split : 2–18 (step 2)
  min_samples_leaf  : 1–9
  max_features      : None, sqrt, log2
```

### 7. Report
Hasil evaluasi dicetak sebagai tabel markdown di notebook dan disimpan ke `report.md`.

---

## Hasil

### Annotation 1

| Fold | Precision | Recall | F1-score |
|------|-----------|--------|----------|
| Fold 1 (S1) | 0.9067 | 0.9284 | 0.9131 |
| Fold 2 (S2) | 0.8614 | 0.8706 | 0.8642 |
| Fold 3 (S3) | 0.9101 | 0.8862 | 0.8972 |
| Fold 4 (S4) | 0.9120 | 0.9385 | 0.9238 |
| **Rata-rata** | **0.8976** | **0.9059** | **0.8996** |

### Annotation 2

| Fold | Precision | Recall | F1-score |
|------|-----------|--------|----------|
| Fold 1 (S1) | 0.4411 | 0.4535 | 0.4275 |
| Fold 2 (S2) | 0.4390 | 0.4772 | 0.4372 |
| Fold 3 (S3) | 0.5691 | 0.5529 | 0.5315 |
| Fold 4 (S4) | 0.4225 | 0.5749 | 0.4815 |
| **Rata-rata** | **0.4679** | **0.5146** | **0.4694** |

> Catatan: Annotation 2 memiliki performa lebih rendah dimungkinkan karena jumlah kelas lebih banyak (14 vs 3), class imbalance yang ekstrem, dan fitur yang digunakan terbatas (hanya 3 fitur).

---

## TODO — Pengembangan Selanjutnya

- [ ] **Tambah fitur ekstraksi** — manfaatkan semua 12 kolom sensor (chest + thigh, accel + gyro)
- [ ] **Handle class imbalance** — dengan SMOTE atau `class_weight='balanced'` (?)
- [ ] **Eksperimen window size** — coba beberapa detik dan juga teknik overlapping agar tiap segmen lebih representatif per aktivitas
- [ ] **Coba model lain** — Random Forest, SVM, atau LSTM untuk perbandingan performa
- [ ] **Tambah subjek** — dataset saat ini hanya 4 subjek; lebih banyak subjek meningkatkan generalisasi