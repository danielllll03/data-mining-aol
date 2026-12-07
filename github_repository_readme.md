# Klasifikasi Status Daerah Tertinggal Kabupaten/Kota (2022–2024)

Proyek akhir mata kuliah **Data Mining (`COMP6140001`)** — **School of Computer Science, BINUS University** menggunakan pendekatan **Knowledge Discovery in Databases (KDD)** untuk memprediksi status daerah *Tertinggal* vs. *Tidak Tertinggal* pada seluruh kabupaten/kota di Indonesia selama periode 2022–2024.

---

## Deskripsi Kasus & Tujuan
Penetapan status daerah tertinggal membutuhkan pemantauan indikator pembangunan yang komprehensif dan objektif. Proyek ini menggabungkan indikator sosial-ekonomi, kemiskinan, sanitasi, dan faktor pendidikan untuk:
1. Membangun pipeline klasifikasi yang bebas dari *data leakage* (baik kebocoran *preprocessing* maupun kebocoran identitas wilayah antar-tahun).
2. Membandingkan kinerja **5 model data mining** berbeda pada kondisi *class imbalance* (`87.9%` Tidak Tertinggal vs. `12.1%` Tertinggal).
3. Mengidentifikasi indikator pembangunan yang paling berpengaruh terhadap status ketertinggalan suatu kabupaten/kota.

---

## Struktur Repository

```text
data-mining-aol/
├── dataset_primary_non_pendidikan_2022_2024.csv   # Dataset indikator kemiskinan, pengeluaran, IPM, dan sanitasi
├── dataset_faktor_pendidikan_2022_2024.csv        # Dataset indikator pendidikan (HLS & RLS)
├── data_mining.ipynb                              # Notebook utama (KDD pipeline, Nested CV, evaluasi & visualisasi)
├── hasil/                                         # Output evaluasi otomatis (gambar grafik & tabel ringkasan CSV)
│   ├── gambar/
│   └── tabel/
└── README.md
```

---

## Ringkasan Dataset
* **Cakupan Data**: `1.542` baris observasi (`514` kabupaten/kota unik × `3` tahun: `2022`, `2023`, `2024`).
* **Kunci Penggabungan (*One-to-One Merge*)**: `tahun` + `provinsi` + `kab_kota`.
* **Distribusi Target (`status`)**:
  * **Tidak Tertinggal (`0`)**: `1.356` baris (`452` kab/kota — `87.9%`)
  * **Tertinggal (`1`)**: `186` baris (`62` kab/kota — `12.1%`)
* **Fitur Prediktor (13 Fitur)**:
  * **Non-Pendidikan (11 fitur)**: `pengeluaran_perkapita`, `ipm_komparabel`, `jumlah_penduduk_miskin_ribu`, `persen_penduduk_miskin`, `p1_kedalaman_kemiskinan`, `p2_keparahan_kemiskinan`, `garis_kemiskinan_rp`, `pct_pengeluaran_makanan`, `pct_rt_miskin_air_layak`, `pct_rt_miskin_jamban`, dan `is_kota` (biner dari `jenis`).
  * **Pendidikan (2 fitur)**: `hls` (*Harapan Lama Sekolah*) dan `rls` (*Rata-rata Lama Sekolah*).

---

## Metodologi & Desain Anti-Leakage
1. **Entity-Based Splitting (`StratifiedGroupKFold`)**: Pengelompokan berdasarkan `kab_kota` memastikan 3 baris tahunan milik satu kabupaten/kota tidak terpecah antara data latih dan data uji.
2. **Preprocessing di Dalam Pipeline**: Imputasi median (`SimpleImputer`), transformasi `log1p` untuk fitur dengan *skewness* tinggi, dan standardisasi (`StandardScaler` untuk model berbasis jarak/gradien) dipelajari hanya dari data latih tiap *fold*.
3. **Nested Cross-Validation**: `5-fold × 3 repeats` pada *outer loop* untuk estimasi performa yang adil, serta `3-fold` pada *inner loop* untuk pemilihan *hyperparameter* dan penanganan *class imbalance*.
4. **Model yang Dibandingkan (5 Algoritma)**:
   * **Logistic Regression (L2)**
   * **Random Forest**
   * **Gradient Boosting (`HistGradientBoostingClassifier`)**
   * **Support Vector Machine — SVM (RBF)**
   * **Decision Tree**
5. **Metrik Evaluasi**: `Precision`, `Recall`, `F1-Score` (kelas *Tertinggal*), dan `PR-AUC` (*Average Precision*) yang sesuai untuk data tidak seimbang.

---

## Cara Menjalankan Kode (Google Colab / Lokal)
Notebook dirancang agar **dapat langsung dijalankan (*Run All*) tanpa perlu upload dataset manual**, karena skrip otomatis mengunduh file CSV dari repository GitHub ini bila belum tersedia di direktori kerja:

1. Buka file notebook (`data_mining.ipynb`) di **Google Colab** atau **Jupyter Notebook**.
2. Jalankan seluruh sel (**Runtime → Run all**).
3. Seluruh tabel evaluasi (`.csv`) dan grafik analisis (`.png`) akan otomatis tersimpan di folder `hasil/tabel/` dan `hasil/gambar/`.

### Kebutuhan Library Python
```bash
pip install numpy pandas scikit-learn matplotlib seaborn imbalanced-learn
```

---

## Anggota Kelompok
* **[Nama Lengkap Anggota 1]** — `[NIM]`
* **[Nama Lengkap Anggota 2]** — `[NIM]`
* **[Nama Lengkap Anggota 3]** — `[NIM]`
* **[Nama Lengkap Anggota 4]** — `[NIM]` *(hapus jika beranggotakan 3 orang)*