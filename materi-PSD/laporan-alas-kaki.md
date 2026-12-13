# Klasifikasi Kerapian Alas Kaki di Depan Laboratorium

*Laporan proyek Sains Data · ekstraksi fitur citra klasik + Machine Learning (tanpa deep learning)*

## 1. Ringkasan

Sistem ini menilai foto area alas kaki (sepatu dan sandal) di depan laboratorium menjadi dua kelas: **Rapi** atau **Tidak Rapi**. Foto diubah menjadi 43 angka (fitur) dengan metode citra klasik, 10 fitur terbaik dipilih otomatis, lalu sebuah Random Forest memberi probabilitas tiap kelas. Hasilnya dipakai lewat website Streamlit, baik dengan mengunggah foto maupun memotret langsung dari kamera.

| Metrik Utama | Nilai |
| --- | --- |
| Jumlah Dataset | 158 gambar dari 7 kelompok foto |
| Seleksi Fitur | 43 fitur masuk → 10 fitur terpilih |
| Akurasi Antar-Kelompok | 75,9% |
| Balanced Accuracy | 0,759 |

**Pustaka:** Python, Pillow, NumPy, SciPy, scikit-image (fitur), scikit-learn (model), pandas, joblib, Streamlit (website). Flask dipakai hanya untuk mode video langsung yang opsional.

## 2. Alur Pembuatan

```mermaid
flowchart TD
A["Foto alas kaki 158 gambar, 7 kelompok"] --> B["Preprocessing: EXIF, RGB, resize 224x224"]
B --> C["Ekstraksi 43 fitur klasik"]
C --> D["StandardScaler"]
D --> E["Seleksi ANOVA: 10 fitur terbaik"]
E --> F["Random Forest 300 pohon"]
F --> G["Evaluasi Leave-One-Group-Out"]
G --> H["Model disimpan model_terbaik.joblib"]
H --> I["Website Streamlit: unggah foto dan kamera"]
```

Urutan kerjanya: (1) foto dikumpulkan per kelompok dan dilabeli; (2) tiap foto diseragamkan lewat `preprocessing.py`; (3) `features.py` dan `features2.py` menghitung 43 fitur; (4) fitur disimpan ke `fitur_citra_v2.csv`; (5) model dilatih dan dievaluasi di notebook; (6) model terbaik disimpan dan dipakai `pipeline.py` serta `app.py`. Preprocessing dan fitur di website adalah modul yang **sama persis** dengan saat pelatihan, supaya angka yang masuk ke model konsisten.

## 3. Preprocessing (`preprocessing.py`)

| Langkah | Penjelasan |
| --- | --- |
| Koreksi rotasi EXIF | Foto dari HP sering tersimpan miring; orientasi dibetulkan lebih dulu. |
| Konversi RGB | Memastikan 3 kanal (alpha atau grayscale dibuang). |
| Batas sisi 1024 px | Sisi terpanjang dibatasi 1024 piksel (`thumbnail`, LANCZOS). |
| Resize 224×224 | Ukuran seragam untuk semua foto, juga dengan LANCZOS. |
| Skala [0,1] | Nilai piksel dibagi 255 dan disimpan sebagai float64. |

## 4. Ekstraksi Fitur: 43 Fitur Klasik

| Kelompok | Jumlah | Nama Fitur | Arti |
| --- | --- | --- | --- |
| Momen warna | 9 | Mean, Std, Skew × R, G, B | Rata-rata, sebaran, dan kemiringan distribusi tiap kanal warna. |
| GLCM (tekstur) | 5 | GLCM_Contrast, Energy, Correlation, Entropy, Homogeneity | Pola hubungan antar piksel bertetangga pada citra keabuan. |
| Tepi dan gradien | 6 | Edge_CannyDensity, Edge_SobelMean, Edge_SobelStd, Orient_Entropy, Orient_HShare, Orient_VShare | Banyak dan arah tepi objek. |
| LBP | 10 | LBP_0 … LBP_9 | Histogram pola tekstur lokal. |
| HSV dan area gelap | 5 | HSV_S_Mean, HSV_S_Std, HSV_V_Mean, HSV_V_Std, Dark_Fraction | Saturasi, kecerahan, dan proporsi piksel gelap. |
| Sebaran spasial | 8 | Grid_EdgeStd, Grid_EdgeEntropy, Edge_Spread, Edge_BottomShare, Dark_NComp, Dark_MeanSize, Dark_SpreadX, Dark_SpreadY | Bagaimana tepi dan gumpalan gelap tersebar di dalam foto. |

### 4.1 Momen warna dan GLCM (`features.py`)

**Momen warna** dihitung per kanal R, G, B: *Mean* (rata-rata), *Std* (simpangan baku populasi, pembagi N), dan *Skewness* = rata-rata dari ((x − μ) / σ)³. Skewness bernilai 0 jika kanal seragam (σ = 0).

**GLCM** dihitung dari grayscale (0,299 R + 0,587 G + 0,114 B) yang dikuantisasi ke 32 level, jarak 1 piksel, pada 4 arah (0°, 45°, 90°, 135°), lalu hasil keempat arah dirata-ratakan. Lima ukuran yang diambil:

| Fitur | Makna |
| --- | --- |
| Contrast | Besar selisih keabuan antar piksel bertetangga; tinggi bila banyak perubahan tajam. |
| Energy (ASM) | Keseragaman tekstur; tinggi bila polanya berulang dan teratur. |
| Correlation | Keterkaitan linear keabuan antar piksel bertetangga. |
| Entropy | Keacakan tekstur; tinggi bila polanya rumit. |
| Homogeneity | Kedekatan nilai piksel bertetangga; tinggi bila area halus. |

### 4.2 Fitur struktur (`features2.py`)

Fitur warna dan GLCM saja ternyata hampir sama dengan tebakan acak (akurasi sekitar 51,7% pada pengujian). Karena kerapian lebih berkaitan dengan *susunan* daripada warna, ditambahkan 29 fitur yang peka terhadap struktur. Sebelum dihitung, citra keabuan diregangkan antara persentil ke-2 dan ke-98 (*normalisasi kontras*) untuk mengurangi pengaruh cahaya.

- **Tepi:** peta tepi Canny (sigma 1,5; ambang 0,05 dan 0,15) → `Edge_CannyDensity`. Besar gradien Sobel → rata-rata dan simpangan bakunya. Arah gradien dibuat histogram 8 bin berbobot besar gradien → entropi arah, serta porsi arah horizontal (`Orient_HShare`) dan vertikal (`Orient_VShare`).
- **LBP:** *Local Binary Pattern* uniform (8 tetangga, radius 1) menghasilkan histogram 10 bin.
- **HSV dan piksel gelap:** rata-rata dan simpangan baku saturasi (S) dan kecerahan (V), serta `Dark_Fraction` yaitu proporsi piksel dengan keabuan di bawah 0,30 (sepatu umumnya lebih gelap daripada lantai).
- **Grid 4×4:** peta tepi dibagi 16 blok. `Grid_EdgeStd` mengukur ketidakmerataan kepadatan tepi antar blok, `Grid_EdgeEntropy` mengukur sebarannya.
- **Sebaran tepi:** `Edge_Spread` (seberapa menyebar titik tepi, dinormalisasi tinggi gambar) dan `Edge_BottomShare` (porsi tepi di separuh bawah).
- **Gumpalan gelap:** area gelap dibersihkan dengan *opening* (disk radius 2), lalu komponen terhubung dihitung: `Dark_NComp` (jumlah, perkiraan jumlah sepatu), `Dark_MeanSize` (ukuran rata-rata), `Dark_SpreadX` dan `Dark_SpreadY` (sebaran horizontal dan vertikal).

## 5. Seleksi Fitur dan Model

Model berupa *pipeline* scikit-learn tiga tahap, dilatih pada seluruh 158 gambar untuk versi final:

1. **StandardScaler**: fitur distandarkan (rata-rata 0, simpangan baku 1).
2. **SelectKBest (ANOVA F, k = 10)**: memilih 10 fitur yang paling membedakan kedua kelas.
3. **RandomForestClassifier**: 300 pohon, `max_depth=None`, `min_samples_leaf=1`, `random_state=42`. Keluarannya probabilitas Rapi dan Tidak Rapi; kelas dengan probabilitas terbesar menjadi hasil.

### 10 fitur terpilih

| Fitur | Arti |
| --- | --- |
| Mean_R, Mean_G | Rata-rata warna merah dan hijau |
| HSV_S_Mean, HSV_V_Mean | Rata-rata saturasi dan kecerahan |
| Grid_EdgeStd, Grid_EdgeEntropy | Ketidakmerataan dan sebaran tepi pada grid 4×4 |
| Edge_Spread | Seberapa tersebar tepi di seluruh gambar |
| Dark_NComp, Dark_MeanSize, Dark_SpreadY | Jumlah, ukuran rata-rata, dan sebaran vertikal gumpalan gelap |

Empat dari sepuluh fitur terpilih berkaitan dengan warna dan kecerahan. Ini menjelaskan mengapa model peka terhadap pencahayaan (lihat bagian 6).

Pemilihan konfigurasi: lima algoritma (KNN, SVM RBF, Random Forest, Decision Tree, Logistic Regression) dibandingkan pada empat kombinasi fitur, dengan *nested* pencarian hyperparameter di dalam lipatan latih agar data uji tidak ikut menentukan parameter. Random Forest dengan seleksi ANOVA k = 10 menjadi yang terbaik.

| Algoritma (fitur ANOVA k=10) | Balanced accuracy |
| --- | --- |
| Random Forest | 0,759 |
| SVM (RBF) | 0,747 |
| Logistic Regression | 0,729 |
| KNN | 0,696 |
| Decision Tree | 0,689 |

Fitur "kuliah" saja (14 fitur warna + GLCM) paling tinggi hanya 0,659. Selisih antar algoritma kecil dibanding variasi antar kelompok foto, jadi peringkatnya tidak bisa dianggap pasti.

## 6. Hasil Evaluasi

> **Skema evaluasi: Leave-One-Group-Out.** Foto satu kelompok diambil pada sesi yang sama sehingga saling mirip. Jika dibagi acak, foto mirip akan ada di data latih dan uji sekaligus dan akurasi tampak terlalu tinggi. Karena itu tiap kelompok bergantian menjadi data uji, sedangkan model dilatih pada enam kelompok lainnya.

### 6.1 Kinerja model terbaik

| Kelas | Precision | Recall | F1 | Jumlah |
| --- | --- | --- | --- | --- |
| Rapi | 0,747 | 0,747 | 0,747 | 75 |
| Tidak Rapi | 0,771 | 0,771 | 0,771 | 83 |

**Confusion Matrix:**

| | Prediksi Rapi | Prediksi Tidak Rapi |
| --- | --- | --- |
| **Asli Rapi** | 56 | 19 |
| **Asli Tidak Rapi** | 19 | 64 |

Dari 158 foto, 38 salah (19 Rapi dikira Tidak Rapi dan 19 sebaliknya). Interval kepercayaan 95% (bootstrap antar kelompok) untuk balanced accuracy: 0,675 sampai 0,841. Pembanding: menebak kelas mayoritas hanya 52,5%, dan uji permutasi memberi p = 0,0033, artinya hasil ini sangat tidak mungkin terjadi karena kebetulan.

### 6.2 Akurasi per kelompok foto

| Kelompok Foto | Akurasi |
| --- | --- |
| Kelompok 1 | 64,3% |
| Kelompok 2 | 66,7% |
| Kelompok 3 | 81,2% |
| Kelompok 4 | 66,7% |
| Kelompok 5 | 87,0% |
| Kelompok 6 | 90,0% |
| Kelompok 7 | 73,3% |

### 6.3 Overfitting dan standar deviasi warna

Random Forest mencapai skor latih 1,000 tetapi hanya 0,759 pada kelompok baru: model cenderung menghafal karena data kecil (bukan underfitting). Menghapus `Std_R/G/B` hanya mengubah balanced accuracy rata-rata sebesar −0,008 dan hanya 2 dari 5 algoritma yang lebih baik dengan Std, jadi kontribusi Std warna tidak terbukti pada data ini.

### 6.4 Uji ketahanan

Setiap foto diubah secara terkontrol, lalu diukur seberapa sering label prediksi tetap sama.

| Perubahan | Label tetap |
| --- | --- |
| Resolusi kecil (480 px) | 100% |
| Dicerminkan horizontal | 100% |
| Kompresi berat (JPEG q=30) | 98,1% |
| Kontras tinggi ×1,3 | 93,0% |
| Kontras rendah ×0,7 | 91,1% |
| Diputar 90° | 82,3% |
| Lebih gelap ×0,6 | 77,8% |
| Agak gelap ×0,8 | 75,3% |
| Agak terang ×1,25 | 72,8% |
| Lebih terang ×1,5 | 65,2% |

Prediksi stabil terhadap ukuran, pencerminan, dan kompresi, tetapi **peka terhadap kecerahan**: foto yang dibuat lebih terang diprediksi Tidak Rapi pada 72% kasus (semula 53%).

## 7. Website (Streamlit)

| File | Fungsi |
| --- | --- |
| `app.py` | Halaman web: tab Uji Gambar, Informasi Model, Tentang. |
| `pipeline.py` | Validasi gambar dan fungsi `predict()`. |
| `preprocessing.py`, `features.py`, `features2.py` | Preprocessing dan 43 fitur (sama dengan pelatihan). |
| `models/model_terbaik.joblib`, `models/config.json` | Model dan metadata (daftar fitur, label, performa). |
| `train_model.py` | Membangun ulang model dari `fitur_citra_v2.csv` bila versi scikit-learn berbeda. |
| `app_kamera.py` | Opsional: deteksi video langsung (Flask). |

### 7.1 Validasi (`validate_image`)

Berkas ditolak jika ekstensi bukan JPG/JPEG/PNG, kosong, lebih dari 10 MB, isinya bukan JPEG/PNG sungguhan, lebih dari 100 megapiksel, sisi terpendek kurang dari 100 px, atau rusak dan tidak bisa didekode.

### 7.2 Prediksi (`predict`)

Gambar dipreprocess, 14 fitur (warna + GLCM) dan 29 fitur struktur dihitung, disusun sesuai urutan 43 fitur di `config.json`, lalu dimasukkan ke pipeline model. Keluarannya: label, probabilitas kedua kelas, dan nilai fitur.

### 7.3 Tampilan dan fitur halaman

- **Satu halaman untuk unggah dan kamera:** kolom kiri untuk unggah foto, kolom kanan untuk kamera laptop/HP (toggle "Nyalakan kamera" agar izin kamera tidak diminta di awal). Hasil memakai foto yang terakhir dimasukkan; jika foto itu dihapus, hasil kembali ke sumber lain yang masih terisi.
- **Foto kamera** diubah ke JPEG RGB dengan koreksi rotasi sebelum divalidasi, agar lolos aturan yang sama dengan unggahan.
- **Hasil:** label, probabilitas Rapi dan Tidak Rapi, bilah kecenderungan, dan tabel fitur beserta artinya.
- **Peringatan:** "model kurang yakin" bila probabilitas kelas terpilih di bawah 60%; "terlalu gelap" bila rata-rata kecerahan di bawah 60 dan "terlalu terang" bila di atas 200 (skala 0 sampai 255).
- **Efisiensi:** model dimuat sekali lewat `st.cache_resource`; semua teks performa dibaca dari `config.json`.
- **Mode video langsung (`app_kamera.py`):** browser mengirim frame JPEG (maksimal 960 px) sekitar tiap 0,7 detik ke endpoint `/predict`; hasil dihaluskan dengan rata-rata 5 frame terakhir dan baru ditampilkan setelah 3 sampel. Bila probabilitas berada dalam ±0,10 dari 0,5, ditampilkan "Belum yakin".

### 7.4 Menjalankan

`pip install -r requirements.txt` lalu `python -m streamlit run app.py` (buka `http://localhost:8501`). Kamera hanya bisa dibuka lewat `localhost` atau alamat `https://`.

## 8. Keterbatasan dan Saran

- Data kecil (158 gambar, 7 kelompok); akurasi bervariasi 64% sampai 90% antar kelompok, sekitar 1 dari 4 foto bisa salah.
- Konfigurasi dipilih dari beberapa kandidat pada data yang sama, sehingga angka 75,9% sedikit optimis. Pengujian paling jujur adalah foto baru yang belum pernah dipakai.
- Model membaca pola warna, tepi, dan gumpalan gelap, bukan benar-benar "memahami" kerapian; ia peka terhadap kecerahan dan jarak pengambilan foto.
- Penilaian kerapian bersifat subjektif; dua foto berlabel Rapi (gambar_008 dan gambar_009, kelompok 1) dinilai Tidak Rapi dengan sangat yakin dan sebaiknya dicek ulang labelnya.

**Saran:** tambah data dengan variasi cahaya, jarak, dan lokasi; uji pada foto baru (20 sampai 30 foto); periksa ulang label yang meragukan; dan pertimbangkan fitur lain seperti HOG atau fitur kontur untuk menangkap kesejajaran sepatu.

*Laporan ini dibuat dari kode proyek `klasifikasicitra` dan notebook `Klasifikasi_Final.ipynb`.*
