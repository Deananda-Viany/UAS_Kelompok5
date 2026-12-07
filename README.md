# Revenue Generation: Analisis Prediksi Kelas Revenue Film dengan XGBoost

Ujian Akhir Semester (UAS) – Analisis Data Bisnis
S1 Sistem Informasi, Universitas Airlangga
2026

## Anggota Kelompok 5

- Bunga Calista Nabila Syaman
- Aura Tahta Imani
- Valensia Agatha M. Pakpahan
- Deananda Viany Manalu

## Deskripsi Penelitian

Penelitian ini merupakan pengembangan dari penelitian
Sharma et al. (2021) mengenai prediksi kelas revenue film
berdasarkan atribut pra-rilis.

Pengembangan dilakukan dengan menerapkan XGBoost sebagai
model standalone dan sebagai pengganti MLP pada ensemble
untuk mengevaluasi peningkatan performa prediksi.

## Dataset

Dataset bersumber dari penelitian Sharma et al. (2021)
yang menggunakan data film dari IMDb.

| Keterangan | Jumlah |
| --- | ---: |
| Jumlah film | 8.181 |
| Jumlah fitur | 180 |
| Kelas revenue | 10 |
| Data setelah balancing | 4.170 |
| Data training | 2.919 |
| Data testing | 1.251 |

File dataset yang digunakan:

`final_feature_vector___with_familiarity_content_cluster_4_genre_5.json`

Sumber dataset: [Movie Dataset](https://drive.google.com/drive/folders/18uJAC1bEKpHUr5BEG2pi4CgpRXdL2HGa)

## Metodologi

1. Data Collection
2. Data Preprocessing
   - Revenue Classification
   - Random Undersampling
   - Min-Max Normalization
3. Train-Test Split (70:30)
4. Ordinal Classification (Frank and Hall)
5. Pengujian XGBoost Standalone
6. Pengujian Ensemble
7. Model Evaluation
8. Pengujian 10 Kali Pengulangan
9. Feature Importance Analysis
10. Prediction Error Analysis

## Model yang Digunakan

### Model Individual

- Logistic Regression
- Support Vector Classifier (SVC)
- Random Forest
- Multi-Layer Perceptron (MLP)
- K-Nearest Neighbors (KNN)
- Extreme Gradient Boosting (XGBoost)

### Ensemble

- Ensemble asli: LR + SVC + RF + MLP
- Ensemble usulan: LR + SVC + RF + XGBoost

## Metrik Evaluasi

- Bingo Accuracy
- One-Class-Away Accuracy

## Source Code

[ADB.ipynb](ADB.ipynb) merupakan notebook utama yang
berisi implementasi metode, pengujian model, evaluasi,
dan visualisasi hasil penelitian.

## Cara Menjalankan Program

1. Buka ADB.ipynb menggunakan Google Colab.
2. Unduh file JSON dari sumber dataset.
3. Sesuaikan path dataset pada notebook.
4. Jalankan seluruh cell secara berurutan.

## Referensi

Sharma et al. (2021) – Penelitian acuan dan sumber dataset.
