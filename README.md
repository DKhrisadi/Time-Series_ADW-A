# Peramalan PDB Triwulanan Industri Makanan dan Minuman Indonesia Menggunakan Metode SARIMA dan Support Vector Regression (SVR)

**Daffa Muhammad Khrisadi** (`NPM 24083010062`)  
Program Studi Sains Data, Fakultas Ilmu Komputer, UPN "Veteran" Jawa Timur  
Mata Kuliah: Analisis Deret Waktu A

Repositori ini berisi seluruh data, kode analisis, notebook eksperimen, grafik evaluasi, dan poster ilmiah akhir untuk perbandingan metode **SARIMA** dan **Support Vector Regression (SVR-RBF)** pada data **Produk Domestik Bruto (PDB) Seri 2010 Atas Dasar Harga Konstan (ADHK 2010) Subsektor Industri Makanan dan Minuman** Indonesia (`2010-Q1` s.d. `2026-Q3`, 67 observasi).

### Akses Cepat

| Artefak | Deskripsi | Tautan |
| :--- | :--- | :--- |
| **Poster Akhir (A1 Portrait PDF)** | Poster ilmiah final 1 halaman (`594 × 841 mm`, Bagian 01–07 + QR kode) | [`Poster/24083010062_Daffa_Muhammad_Khrisadi_Poster_Akhir.pdf`](Poster/24083010062_Daffa_Muhammad_Khrisadi_Poster_Akhir.pdf) |
| **Dataset Utama** | PDB ADHK 2010 triwulanan BPS (`2010-Q1`–`2026-Q3`, 67 obs) | [`data/pdb_industri_makanan_minuman_bps.csv`](data/pdb_industri_makanan_minuman_bps.csv) |
| **Progress 1 — EDA & Baseline** | Kualitas data, split kronologis, uji stasioneritas awal, dan 3 baseline | [`notebook/Analisis_Deret_Waktu_PDB_Mamin.ipynb`](notebook/Analisis_Deret_Waktu_PDB_Mamin.ipynb) |
| **Progress 2 — Draf Poster (50%)** | Draf awal poster ilmiah hingga Bagian 04 (baseline) | [`Poster/24083010062_Daffa Muhammad Khrisadi_Progress2.pdf`](Poster/24083010062_Daffa%20Muhammad%20Khrisadi_Progress2.pdf) |
| **Progress 3 — Pemodelan SARIMA** | Diferensiasi, seleksi 14 kandidat SARIMA, diagnostik residual, validasi | [`notebook/Progress3_Pemodelan_SARIMA.ipynb`](notebook/Progress3_Pemodelan_SARIMA.ipynb) |
| **Progress 4 — Pemodelan SVR-RBF** | Fitur lag/kalender, tuning `TimeSeriesSplit`, evaluasi validasi vs SARIMA | [`notebook/Progress4_Pemodelan_SVR.ipynb`](notebook/Progress4_Pemodelan_SVR.ipynb) |
| **Progress 5 — Evaluasi Test Set** | Refit `Train+Val` (59 obs), uji final `2024-Q4`–`2026-Q3`, ekspor grafik | [`notebook/Progress5_Evaluasi_Final_TestSet.ipynb`](notebook/Progress5_Evaluasi_Final_TestSet.ipynb) |

---

## 1. Latar Belakang

Subsektor Industri Makanan dan Minuman merupakan kontributor terbesar pada PDB Industri Pengolahan Non-Migas di Indonesia dengan rata-rata pangsa sekitar **34,04%** (mencapai **39,08%** pada periode terbaru). Peramalan kinerja subsektor ini penting untuk memantau pertumbuhan riil manufaktur dan mendukung perencanaan kebijakan industri.

Dari sisi deret waktu, data ini memiliki tiga karakteristik utama:
- **Tidak stasioner:** Nilai produksi riil terus tumbuh lebih dari tiga kali lipat dari **Rp85.184,0 Miliar** (`2010-Q1`) menjadi **Rp261.225,3 Miliar** (`2026-Q3`), disertai fluktuasi kuartalan yang makin melebar.
- **Musiman kuartalan:** Produksi cenderung meningkat pada pertengahan tahun (Q2–Q3) dan melandai pada akhir maupun awal tahun (Q4–Q1).
- **Efek pergeseran hari raya:** Periode Ramadan dan Idul Fitri maju sekitar 11 hari setiap tahun (bergeser dari Q3 di `2010–2013`, ke Q2 di `2017–2022`, hingga masuk ke Q1 pada `2025–2026`) serta adanya perubahan kemiringan tren pasca-pandemi COVID-19.

---

## 2. Dataset

Data bersumber dari **Badan Pusat Statistik (BPS)** melalui **Pusat Data dan Informasi (Pusdatin) Kementerian Perindustrian**, tersimpan pada [`data/pdb_industri_makanan_minuman_bps.csv`](data/pdb_industri_makanan_minuman_bps.csv). Dataset berfrekuensi **triwulanan** dari **`2010-Q1` hingga `2026-Q3`** (**67 observasi**, tanpa *missing value* maupun duplikasi).

| Kolom | Deskripsi Singkat |
| :--- | :--- |
| `periode`, `tanggal`, `tahun`, `triwulan` | Penanda waktu kuartalan (`2010-Q1` s.d. `2026-Q3`). |
| `pdb_mamin_adhk_miliar_rp` | **Variabel Target:** PDB Industri Makanan & Minuman Harga Konstan 2010 (Miliar Rupiah). |
| `pdb_mamin_adhb_miliar_rp` | PDB Industri Makanan & Minuman Harga Berlaku (Miliar Rupiah) sebagai pembanding nominal. |
| `pdb_industri_nonmigas_adhk_miliar_rp` | Total PDB Industri Pengolahan Non-Migas ADHK 2010 (Miliar Rupiah). |
| `hari_ramadan_idul_fitri` | Jumlah hari periode Ramadan dan Idul Fitri yang jatuh pada triwulan terkait. |

---

## 3. Metode

Alur analisis disusun secara bertahap tanpa kebocoran data masa depan (*no data leakage*):

1. **Pembagian Data Kronologis:** Data dibagi berurutan menjadi **Training Set** (`2010-Q1`–`2022-Q3`, 51 observasi), **Validation Set** (`2022-Q4`–`2024-Q3`, 8 observasi), dan **Test Set** (`2024-Q4`–`2026-Q3`, 8 observasi).
2. **Eksplorasi Data (EDA):** Meliputi pemeriksaan kualitas data, pemisahan komponen tren dan musiman dengan dekomposisi **STL**, analisis pertumbuhan antar-triwulan (*q-to-q*), pemetaan pergeseran hari raya, serta deteksi *outlier* menggunakan *Robust Z-Score*.
3. **Uji Stasioneritas:** Dilakukan pada *Training Set* melalui visualisasi *Rolling Mean* dan *Rolling Standard Deviation*, evaluasi stabilitas varians dengan **Box-Cox**, plot **ACF & PACF**, serta uji statistik **ADF** dan **KPSS**.
4. **Model Baseline Awal:** Membangun tiga model acuan sederhana pada *Training Set* untuk dievaluasi di *Validation Set*, yaitu **Naive (Last Value)**, **Seasonal Naive**, dan **Regresi Log-Linear Trend + Seasonal Dummy (OLS)**.
5. **Model Statistik Utama — SARIMA (Progress 3):** Melakukan transformasi logaritma dan uji diferensiasi ($d, D, s=4$) pada *Training Set*, identifikasi kandidat orde via ACF/PACF, estimasi serta seleksi kandidat model **SARIMA** berdasarkan AIC/AICc/BIC per rezim, validasi diagnostik residual (*Ljung-Box*, *Shapiro-Wilk*, *Jarque-Bera*, dan *ARCH-LM*), serta evaluasi 8 langkah pada *Validation Set*.
6. **Model Pembanding — SVR-RBF (Progress 4):** Melakukan rekayasa fitur *lag* musiman dan kalender (dummy kuartal dan hari Ramadan) pada target diferensiasi pertama logaritma tanpa kebocoran data, *hyperparameter tuning* kronologis (`TimeSeriesSplit` 4 fold dengan `StandardScaler` di dalam fold), peramalan rekursif 8 triwulan, serta perbandingan sementara melawan SARIMA dan baseline pada *Validation Set*.
7. **Evaluasi Akhir Test Set & Ekspor Grafik Poster (Progress 5):** Melatih ulang (*refit*) konfigurasi final **SARIMA** dan **SVR-RBF** pada gabungan `Train + Validation` (59 observasi: `2010-Q1`–`2024-Q3`) tanpa retuning ulang, mengevaluasi perbandingan akhir pada **Test Set (`2024-Q4`–`2026-Q3`, 8 triwulan)** melawan baseline, melakukan bedah penyebab perbedaan performa, serta mengekspor 3 grafik 300 DPI siap pakai ke `Poster/figures/`.
8. **Poster Ilmiah Akhir A1 & Finalisasi Repositori (Progress 6):** Menyusun poster ilmiah akhir format **A1 potret (`594 × 841 mm`, 1 halaman PDF)** lengkap Bagian 01–07 (Latar Belakang, Data, Metode, Hasil dan Pembahasan, Kesimpulan dan Keterbatasan, Penelitian Selanjutnya, serta Daftar Pustaka dan QR tautan kode), memverifikasi konsistensi seluruh angka dan keterbacaan QR, serta merapikan dokumentasi akhir repositori.

---

## 4. Evaluasi Model (Sesuai Hasil Notebook)

Performa peramalan diukur dalam satuan asli (Miliar Rupiah) menggunakan **RMSE** dan **MAE** (rata-rata besar kesalahan nominal), **MAPE** dan **sMAPE** (rata-rata persentase kesalahan relatif), serta **MASE** (rasio MAE terhadap kesalahan *in-sample Seasonal Naive* $s=4$ pada *Training Set* sebesar `9.277,56` miliar rupiah).

### Hasil Uji Stasioneritas (*Training Set*, $N = 51$)
Estimasi Box-Cox menghasilkan nilai optimal `lambda = 0,6817`. Data level asli maupun logaritma **belum stasioner** (`ADF p > 0,05`, `KPSS p = 0,01`). Setelah diferensiasi ganda pada skala logaritma ($\Delta\Delta_4 \ln Y_t$), kedua uji menyatakan deret telah **stasioner penuh**:

| Deret Uji (*Training Set*) | ADF *Stat* (`c`) | ADF *p-value* (`c`) | KPSS *p-value* (`c`) | Kesimpulan ($\alpha = 5\%$) |
| :--- | ---: | ---: | ---: | :---: |
| **Data Asli $Y_t$ (Level)** | -0,4254 | 0,9058 | 0,0100 | Tidak Stasioner |
| **Transformasi Logaritma $\ln(Y_t)$** | -1,8490 | 0,3564 | 0,0100 | Tidak Stasioner |
| **Diferensiasi Non-Musiman $\Delta\ln(Y_t)$** | -1,1178 | 0,7079 | 0,1000 | Parsial (KPSS lolos) |
| **Diferensiasi Musiman $\Delta_4\ln(Y_t)$** | -1,1546 | 0,6928 | 0,0231 | Tidak Stasioner |
| **Diferensiasi Ganda $\Delta\Delta_4\ln(Y_t)$** | **-6,3315** | **0,0000** | **0,1000** | **Stasioner** |

### Hasil Evaluasi Baseline, SARIMA, dan SVR-RBF (*Validation Set*: `2022-Q4` – `2024-Q3`)

| Model | Keterangan | RMSE (Miliar Rp) | MAE (Miliar Rp) | MAPE (%) | sMAPE (%) | MASE |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| **`SVR-RBF` Diff 1 (`lag 1, 2, 4 + Kuartal + Ramadan`) — Terpilih** | `C=0,5; eps=0,02; g=0,01` | **3.185,84** | 2.847,65 | 1,329% | 1,336% | 0,307 |
| **`SARIMA(0,1,0)(1,0,0)_4 + drift` (Log) — Terpilih** | Lolos Diagnostik | 3.189,90 | **2.177,65** | **1,023%** | **1,033%** | **0,235** |
| `SVR-RBF` Diff 1 (`lag 1, 2, 4 + Kuartal`) | `C=0,5; eps=0,02; g=0,01` | 3.331,45 | 3.149,59 | 1,463% | 1,467% | 0,339 |
| `SVR-RBF` Diff 1 (`lag 1, 4`) | `C=1,0; eps=0,005; g=0,01` | 3.618,08 | 2.629,47 | 1,226% | 1,237% | 0,283 |
| `SARIMA(0,1,0)(2,0,0)_4 + drift` (Log) | Lolos Diagnostik | 4.004,44 | 3.251,33 | 1,511% | 1,528% | 0,350 |
| `SARIMA(1,0,0)(1,1,0)_4 + drift` (Log) | Lolos Diagnostik | 4.475,78 | 3.763,61 | 1,735% | 1,735% | 0,406 |
| `SVR-RBF` Level `ln(Y)` (`lag 1, 4 + Kuartal + Waktu`) | Saturasi Tren | 9.738,40 | 8.805,98 | 4,052% | 4,154% | 0,949 |
| Baseline 1 — Naive (Last Value) | Baseline | 9.407,24 | 7.475,00 | 3,387% | 3,474% | 0,806 |
| Baseline 2 — Seasonal Naive ($s = 4$) | Baseline | 17.789,37 | 16.540,02 | 7,627% | 7,977% | 1,783 |
| Baseline 3 — Log-Linear + Seasonal OLS | Baseline | 23.407,15 | 22.724,00 | 10,481% | 9,935% | 2,449 |

- **`SVR-RBF` pada target diferensiasi pertama logaritma** (`lag 1, 2, 4 + dummy kuartal + hari Ramadan`, `C = 0,5`, `epsilon = 0,02`, `gamma = 0,01`) mengatasi kelemahan ekstrapolasi tren kernel RBF pada skala level dan memangkas RMSE sebesar **66,1%** dibanding *baseline* Naive serta **82,1%** dibanding Seasonal Naive.
- **Perbandingan Sementara (Validation Set):** `SVR-RBF` unggul sangat tipis pada RMSE (`3.185,84` vs `3.189,90` miliar rupiah) karena meredam lonjakan galat Q4, sementara `SARIMA(0,1,0)(1,0,0)_4 + drift` lebih unggul pada MAE (`2.177,65` vs `2.847,65`), MAPE (`1,023%` vs `1,329%`), dan MASE (`0,235` vs `0,307`).

### Hasil Evaluasi Akhir (*Test Set*: `2024-Q4` – `2026-Q3`, Refit pada `Train + Validation` 59 Observasi)

Penyebut MASE pada evaluasi akhir dihitung dari kesalahan *in-sample Seasonal Naive* ($s=4$) pada gabungan `Train + Validation` sebesar `9.549,72` miliar rupiah.

| Model | RMSE (Miliar Rp) | MAE (Miliar Rp) | MAPE (%) | sMAPE (%) | MASE | 1-Step RMSE | PI 95% |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **`SARIMA(0,1,0)(1,0,0)_4 + drift` (Log) — Terbaik** | **1.258,77** | **1.091,98** | **0,443%** | **0,443%** | **0,114** | **1.365,05** | **8/8** |
| `SVR-RBF` Diff 1 (`lag 1, 2, 4 + Kuartal + Ramadan`) | 6.039,04 | 5.125,91 | 2,087% | 2,117% | 0,537 | 3.867,34 | - |
| Baseline 3 — Log-Linear + Seasonal OLS | 16.962,82 | 16.392,86 | 6,717% | 6,486% | 1,717 | - | - |
| Baseline 1 — Naive (Last Value) | 17.302,98 | 14.284,64 | 5,720% | 5,965% | 1,496 | - | - |
| Baseline 2 — Seasonal Naive ($s = 4$) | 23.391,10 | 21.930,69 | 8,908% | 9,376% | 2,296 | - | - |

- **Keunggulan Tegas SARIMA pada Periode Uji:** `SARIMA(0,1,0)(1,0,0)_4 + drift` tetap lolos seluruh uji diagnostik pasca-refit (*Ljung-Box* lag 4/8/12 $p \ge 0,0614$; *Shapiro-Wilk* $p = 0,1439$; *ARCH-LM* $p = 0,6812$), memangkas RMSE sebesar **94,6%** dibanding Seasonal Naive, unggul di **7 dari 8 triwulan uji** atas SVR-RBF (*Wilcoxon signed-rank* $p = 0,0234$), dan seluruh galat triwulanannya berada di dalam PI 95% (8/8) dengan galat absolut maksimum **0,85%**.
- **Analisis Performa SVR-RBF:** `SVR-RBF` tetap jauh mengungguli seluruh baseline (-74,2% RMSE vs Seasonal Naive), tetapi mengalami pelebaran galat pada `2025-Q4` (`-9.449,1 M Rp`) dan `2026-Q1` (`-9.868,4 M Rp`) akibat akumulasi galat peramalan rekursif 8 langkah serta pergeseran penuh Ramadan ke Q1 (`31–32` hari) yang hampir tidak pernah muncul pada periode pelatihan awal.

---

## 5. Kesimpulan, Keterbatasan, dan Penelitian Selanjutnya

- **Kesimpulan:** Pada periode uji `2024-Q4` hingga `2026-Q3` (8 triwulan), `SARIMA(0,1,0)(1,0,0)_4 + drift` pada skala logaritma menghasilkan kesalahan peramalan jauh lebih kecil dibandingkan `SVR-RBF` (`RMSE 1.258,77` vs `6.039,04` miliar rupiah; `MAE 1.091,98` vs `5.125,91` miliar rupiah; `MASE 0,114` vs `0,537`). Temuan ini mendukung keunggulan SARIMA pada eksperimen ini, dan bukan kesimpulan umum untuk seluruh deret waktu.
- **Keterbatasan:** Penelitian hanya menguji satu deret waktu (67 observasi) dan satu periode uji 8 triwulan tanpa evaluasi bergulir (*rolling-origin*) di periode uji. Selain itu, `SVR-RBF` rekursif 7 fitur rentan terhadap pergeseran penuh Ramadan ke Q1 dan belum menggunakan peubah makroekonomi eksternal.
- **Penelitian Selanjutnya:** (1) Menerapkan validasi bergulir pada berbagai periode dan horizon (`4`, `8`, dan `12` triwulan); (2) membandingkan strategi prediksi langsung (*direct multi-step*) dan seleksi fitur parsimoni pada SVR-RBF untuk menekan akumulasi galat rekursif; serta (3) menambahkan peubah penjelas makroekonomi seperti inflasi pangan, indeks produksi industri, dan pengeluaran konsumsi rumah tangga.

---

## 6. Struktur Folder & Cara Menjalankan

```text
Time-Series_ADW-A/
├── Poster/
│   ├── 24083010062_Daffa_Muhammad_Khrisadi_Poster_Akhir.pdf   # Progress 6: Poster Ilmiah Akhir A1 Portrait (1 halaman)
│   ├── 24083010062_Daffa Muhammad Khrisadi_Progress2.pdf      # Progress 2: Draf Poster 50% (arsip progres)
│   └── figures/
│       ├── fig1_data_aktual_split.png                         # 300 DPI — Grafik data aktual & split kronologis (Bagian 02)
│       ├── fig2_perbandingan_test_set.png                     # 300 DPI — Grafik utama aktual vs SARIMA vs SVR-RBF (Bagian 04)
│       └── fig3_metrik_dan_galat_test.png                     # 300 DPI — Grafik perbandingan RMSE/MASE & galat per triwulan
├── data/
│   └── pdb_industri_makanan_minuman_bps.csv                   # Dataset BPS triwulanan 2010-Q1 s.d. 2026-Q3
├── notebook/
│   ├── Analisis_Deret_Waktu_PDB_Mamin.ipynb                   # Progress 1: EDA, Stasioneritas Awal, & Baseline
│   ├── Progress3_Pemodelan_SARIMA.ipynb                       # Progress 3: Diferensiasi, Pemodelan SARIMA, Diagnostik, & Validasi
│   ├── Progress4_Pemodelan_SVR.ipynb                          # Progress 4: Fitur Lag/Kalender, Tuning SVR-RBF, & Perbandingan Validasi
│   └── Progress5_Evaluasi_Final_TestSet.ipynb                 # Progress 5: Refit Train+Val, Evaluasi Akhir Test Set, & Ekspor Grafik
├── requirements.txt
└── README.md
```

### Reproduksibilitas

Semua notebook dapat dijalankan ulang secara berurutan dari awal hingga akhir tanpa kesalahan:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Jalankan notebook secara berurutan (Progress 1 -> 3 -> 4 -> 5)
jupyter lab notebook/Analisis_Deret_Waktu_PDB_Mamin.ipynb
jupyter lab notebook/Progress3_Pemodelan_SARIMA.ipynb
jupyter lab notebook/Progress4_Pemodelan_SVR.ipynb
jupyter lab notebook/Progress5_Evaluasi_Final_TestSet.ipynb
```

---

## 7. Daftar Pustaka

1. Badan Pusat Statistik (BPS) & Pusdatin Kementerian Perindustrian. (2026). *PDB Seri 2010 ADHK Subsektor Industri Makanan dan Minuman 2010-Q1–2026-Q3*. https://www.bps.go.id
2. Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (edisi ke-3). OTexts. https://otexts.com/fpp3/
3. Hyndman, R. J., & Koehler, A. B. (2006). Another look at measures of forecast accuracy. *International Journal of Forecasting*, 22(4), 679–688.
4. Drucker, H., Burges, C. J. C., Kaufman, L., Smola, A., & Vapnik, V. (1997). Support vector regression machines. *Advances in Neural Information Processing Systems*, 9, 155–161.
