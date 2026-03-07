# King County House Price Prediction

**End-to-End Machine Learning Pipeline: From Preprocessing to Model Deployment**

## Project Overview

Proyek ini bertujuan untuk membangun model prediktif yang mampu menaksir harga properti di King County dengan tingkat akurasi tinggi. Fokus utama dalam tugas ini adalah pada tahap **Data Preprocessing** dan **Feature Engineering**. Kualitas data yang bersih dan relevan adalah kunci utama untuk menghasilkan model Machine Learning yang optimal dan bebas dari bias.

Target performa yang ditetapkan untuk proyek ini adalah mencapai **R2 Score ≥ 85%**.

## Technical Stack & Tools

Pengerjaan proyek ini didukung oleh ekosistem Python dengan pustaka standar industri:

* **Development:** Python 3.12, Jupyter Notebook.
* **Data Manipulation:** `Pandas` untuk *data wrangling* dan `NumPy` untuk komputasi numerik.
* **Visualization:** `Seaborn` dan `Matplotlib` untuk analisis distribusi serta evaluasi model.
* **Machine Learning:** `Scikit-Learn` untuk pembagian subset data dan metrik evaluasi regresi.
* **Algorithm:** `XGBoost Regressor` sebagai algoritma utama berbasis *gradient boosting*.
* **Model Persistence:** `Pickle` untuk mengekspor model yang telah dilatih.

## Workflow Systematics

### 1. Data Engineering & Preprocessing

Data mentah diproses secara ketat untuk menjamin kualitas input:

* **Handling Duplicates:** Membersihkan data redundan untuk menjaga integritas informasi.
* **Feature Engineering:** Mengekstraksi tahun penjualan dan menghitung **House Age** (Usia Bangunan) guna memberikan parameter depresiasi nilai properti pada model.
* **Outlier Removal:** Menggunakan metode **Interquartile Range (IQR)** untuk mengeliminasi data ekstrem yang dapat mendistorsi akurasi regresi.

### 2. Model Development & Optimization

Tahapan implementasi algoritma prediksi:

* **Train-Test Split:** Membagi dataset menjadi porsi latih (80%) dan porsi uji (20%).
* **Hyperparameter Tuning:** Mengimplementasikan **GridSearchCV** untuk mengoptimasi parameter `n_estimators`, `max_depth`, dan `learning_rate`.
* **Cross Validation:** Menggunakan 5-fold CV untuk memastikan stabilitas model pada berbagai variasi subset data.

## Evaluation & Results

Model akhir menunjukkan performa yang sangat memuaskan dan berhasil melampaui target awal:

* **R2 Score:** Mencapai **88% (0.88)**.
* **Actual vs Predicted Plot:** Titik data mengikuti garis linear dengan konsisten, menandakan tingkat residu kesalahan prediksi yang sangat rendah.

## Repository Structure

* `kc_house_data.csv`: Dataset original properti King County.
* `kc_house_data_clean.csv`: Dataset yang telah melalui proses pembersihan dan digunakan untuk *training*.
* `Preprocessing_Datahouse.ipynb`: Dokumentasi tahap Exploratory Data Analysis (EDA) dan *preprocessing*.
* `Processing_Datahouse.ipynb`: Dokumentasi tahap pelatihan model XGBoost, *tuning*, dan evaluasi.
* `model.pkl`: *Serialized model* yang siap di-*deploy* untuk memprediksi data baru.

---

**Author:**
Vaidon Shello Sinambela
Teknik Informatika - Universitas Sumatera Utara 

---
