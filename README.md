# 🏦 Fraud Detection — Logistic Regression Baseline Model
**Platform:** Python | Google Colab  
**Domain:** Fraud Detection & Risk Scoring — Digital Banking  
**Periode Data:** Simulasi Transaksi Perbankan Digital

---

## 📌 Latar Belakang

Proyek ini membangun **baseline model deteksi fraud transaksi perbankan** 
menggunakan Logistic Regression sebagai langkah awal sebelum pengembangan 
model yang lebih kompleks.

Proyek ini merupakan **upgrade dari portofolio Fraud Detection berbasis 
Benford's Law** — menambahkan pendekatan supervised machine learning untuk 
menghasilkan prediksi probabilistik per transaksi, bukan hanya deteksi 
anomali statis.

Di lingkungan perbankan, model seperti ini menjadi fondasi sistem 
**Suspicious Transaction Report (STR)** yang wajib dilaporkan bank 
ke PPATK sesuai POJK No.12/2017 tentang Penerapan APU-PPT.

---

## 🔧 Teknologi yang Digunakan

| Tools | Fungsi |
|-------|--------|
| Python (Pandas, NumPy) | Data loading, cleaning, EDA |
| Scikit-learn | Logistic Regression, evaluation metrics |
| Matplotlib & Seaborn | Visualisasi EDA & evaluasi model |
| Google Colab | Development environment |

---

## 📊 Dataset

```
Total transaksi : 7.000 baris
Fraud           : 721 kasus (10.3%) — imbalanced dataset
Non-fraud       : 6.279 kasus (89.7%)
Missing values  : ~15% di beberapa kolom kunci
```

**Fitur yang digunakan:**

| Fitur | Deskripsi | Fraud Signal |
|-------|-----------|--------------|
| transaction_amount | Nilai transaksi | Terlalu kecil/besar = mencurigakan |
| hour_of_day | Jam transaksi | Dini hari = off-peak exploitation |
| distance_from_home | Jarak dari domisili nasabah | Jauh = geolocation anomaly |
| velocity_score | Kecepatan frekuensi transaksi | Tinggi = kartu dicuri |
| is_first_transaction | Transaksi pertama atau tidak | Pertama + nilai besar = red flag |
| customer_age | Usia nasabah | Sangat muda/tua = target rentan |
| prev_transactions | Riwayat transaksi | Sedikit = unverified account |
| network_quality | Kualitas jaringan | Buruk = akses tidak wajar |
| device_type | Jenis perangkat | Tidak dikenal = akses tidak sah |
| is_weekend | Hari libur atau tidak | Weekend = monitoring lebih longgar |
| num_items | Jumlah item | Ekstrem = pola tidak wajar |
| store_type | Jenis merchant | Merchant berisiko tinggi |

---

## 🏗️ Metodologi

```
1. DATA AUDIT
   → Cek dimensi, missing values, distribusi target

2. DATA CLEANING
   → Hapus transaction_id (bukan fitur prediktif)
   → Isi missing values dengan median
     (robust terhadap outlier nilai transaksi ekstrem)

3. EXPLORATORY DATA ANALYSIS
   → Distribusi nilai transaksi fraud vs non-fraud
   → Fraud rate per jam transaksi
   → Jarak dari rumah nasabah
   → Velocity score distribution
   → Korelasi fitur dengan target fraud

4. MODELING
   → Train-Test Split 80:20 dengan stratifikasi
   → StandardScaler untuk normalisasi fitur
   → Logistic Regression dengan class_weight='balanced'
   → Threshold optimization menggunakan F1-Score

5. EVALUASI
   → Confusion Matrix
   → Precision, Recall, F1-Score
   → AUC-ROC Curve
   → Analisis dampak finansial per threshold

6. ANALISIS KRITIS
   → Identifikasi keterbatasan model
   → Rekomendasi pengembangan selanjutnya
```

---

## 🔍 Key Findings

### Fraud Signal Terkuat
```
1. distance_from_home   → Geolocation anomaly — sinyal terkuat
2. velocity_score       → Rapid transaction pattern
3. is_first_transaction → Unverified account risk
4. hour_of_day          → Off-peak exploitation (00.00-01.30)
```

### Hasil Model
```
Threshold Optimal : 0.51 (F1-Score terbaik)
Recall            : 47.22%
Precision         : 12.64%
F1-Score          : ~20%
AUC-ROC           : (lihat notebook)
```

### Temuan Pola Fraud
```
→ Transaksi fraud paling sering terjadi jam 00.00-01.30
  (off-peak exploitation — monitoring sistem lebih longgar)
→ Jarak dari rumah adalah prediktor terkuat
  (impossible travel fraud — transaksi dari lokasi mustahil)
→ Transaksi pertama dengan nilai besar = red flag utama
→ Velocity score tinggi = indikasi kartu dicuri & dieksploitasi
```

---

## ⚠️ Analisis Kritis — Mengapa Belum Optimal?

Recall 47% **belum memenuhi standar industri perbankan** 
(minimal 75-80% sesuai best practice fraud detection).

Tiga faktor penyebab yang teridentifikasi:

**1. Keterbatasan Model**
```
Logistic Regression mengasumsikan hubungan LINEAR antar variabel.
Pola fraud di dunia nyata sangat non-linear dan kompleks —
tidak bisa ditangkap sepenuhnya oleh model linear.
```

**2. Imbalanced Dataset Belum Optimal**
```
class_weight='balanced' membantu tapi belum cukup.
Rasio 90:10 membutuhkan teknik oversampling seperti SMOTE
untuk hasil yang lebih representatif.
```

**3. Missing Values Tinggi**
```
~15% data di kolom kunci (velocity_score, customer_age)
diisi dengan median — berpotensi mendistorsi pola asli fraud.
```

---

## 🚀 Rekomendasi Pengembangan

**Jangka Pendek**
```
→ Implementasi SMOTE untuk oversample kasus fraud
→ Threshold tuning berbasis risk appetite bank
  (berapa toleransi FP vs FN yang bisa diterima?)
```

**Jangka Menengah**
```
→ Upgrade ke Random Forest atau XGBoost
  (mampu tangkap pola non-linear fraud)
→ Feature engineering: tambah variabel waktu
  (selisih transaksi terakhir, rata-rata 7 hari)
```

**Jangka Panjang**
```
→ Real-time scoring pipeline:
  Core Banking → API → Model → Alert System → M&E Dashboard
→ Model retraining berkala setiap 3 bulan
  (pola fraud terus berevolusi mengikuti modus baru)
```

---

## 💡 Konsep Perbankan yang Diterapkan

- **Imbalanced Dataset Handling** — class_weight untuk fraud minority class
- **Threshold Optimization** — kalibrasi sesuai risk appetite bank
- **Precision-Recall Trade-off** — FN vs FP cost analysis di perbankan
- **Geolocation Anomaly Detection** — impossible travel fraud pattern
- **Off-peak Exploitation** — pola fraud di jam monitoring longgar
- **Velocity Analysis** — rapid transaction sebagai fraud signal
- **STR (Suspicious Transaction Report)** — konteks pelaporan ke PPATK
- **FATF Geolocation Recommendation** — standar internasional fraud detection

---

## 📋 Referensi Regulasi

```
→ POJK No.12/2017 — Penerapan Program APU-PPT
→ POJK No.11/2022 — Penyelenggaraan Teknologi Informasi
→ Rekomendasi FATF tentang Geolocation Fraud Detection
→ ACFE Fraud Framework — metodologi risk scoring
```

---

## 🎯 Relevansi dengan Posisi M&E Digital Banking

Proyek ini dirancang bukan untuk menjadi Data Scientist —
tapi untuk membangun **pemahaman mendalam tentang sistem 
fraud detection** yang akan dimonitor dan dievaluasi 
oleh unit M&E.

Dengan memahami cara kerja model dari dalam:

✅ Bisa evaluasi output sistem fraud detection secara kritis  
✅ Bisa komunikasi efektif dengan Tim IT & Risk Management  
✅ Bisa identifikasi kapan model perlu dikalibrasi ulang  
✅ Bisa susun rekomendasi improvement berbasis data  
✅ Bisa jelaskan temuan fraud kepada manajemen dalam bahasa bisnis  

---

## 📁 File

```
fraud_logistic_regression.ipynb  → Notebook lengkap
fraud_raw.csv                    → Dataset transaksi

```

---

*Dibuat oleh Muhammad Fauzi Romadhoni — Portfolio Fraud Detection*
