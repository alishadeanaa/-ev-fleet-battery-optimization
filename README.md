# UAS Teknik Optimasi Kelompok 3

**Penjadwalan Armada dan Baterai Kendaraan Listrik (EV)**

Program Studi S1 Sains Data, Universitas Negeri Surabaya
Dosen: Dr. Belgis Ainatul Iza, S.Si., M.Mat.

| Komponen | Ketentuan Kelompok 3 |
|---|---|
| Data Tahap 1 | Sheet `Matriks_Penugasan` |
| Data Tahap 2 | Sheet `Data_1` |
| Skenario Bagian B | Skenario 3: Pembatasan Jadwal Bengkel dan Kapasitas Gardu |
| Tahap 1 | Assignment Problem (`scipy.optimize.linear_sum_assignment`) + verifikasi Metode Hungarian |
| Tahap 2 | Integer Linear Programming (`scipy.optimize.milp`, solver HiGHS) |

## Struktur Repositori

```
.
├── data/
│   └── Dataset_Optimasi_EV.xlsx          # sheet Matriks_Penugasan dan Data_1
├── docs/
│   └── Soal_UAS_Optimasi_2026.pdf        # soal UAS
├── notebooks/
│   ├── UAS_Teknik_Optimasi_Kelompok_3_Final.ipynb   # notebook final, semua tahap
│   ├── UAS_Optimasi_Kelompok_3_Gabungan.ipynb       # gabungan notebook Anggota 1-3, hasil Excel + ZIP
│   └── anggota/
│       ├── UAS_Optimasi_Kelompok_3_Anggota_1_Assignment.ipynb   # Tahap 1A, Hungarian, 1B, Grafik 1-5
│       ├── UAS_Optimasi_Kelompok_3_Anggota_2_ILP_Normal.ipynb   # Data_1, Tahap 2A, Grafik 6-7
│       └── UAS_Optimasi_Kelompok_3_Anggota_3_ILP_Gangguan.ipynb # Tahap 2B, Grafik 8-12, integrasi
└── results/
    ├── Hasil_Optimasi_Kelompok_3.xlsx           # hasil akhir dari notebook final
    ├── Hasil_Optimasi_Kelompok_3_Gabungan.xlsx  # hasil integrasi (Anggota 3 / notebook Gabungan)
    ├── UAS_Optimasi_Kelompok_3_Hasil_Gabungan.zip  # Excel gabungan + Excel anggota + grafik
    ├── anggota/Hasil_Anggota_{1,2,3}.xlsx
    └── grafik_UAS_Kelompok3/                    # 12 grafik PNG, 300 DPI
```

## Cara Menjalankan

Library yang dipakai: `numpy`, `pandas`, `scipy` (versi 1.9 ke atas untuk `milp`), `matplotlib`, `seaborn`, dan `openpyxl`.

Notebook anggota dijalankan berurutan dari folder `notebooks/anggota/`:

1. `UAS_Optimasi_Kelompok_3_Anggota_1_Assignment.ipynb`
2. `UAS_Optimasi_Kelompok_3_Anggota_2_ILP_Normal.ipynb`
3. `UAS_Optimasi_Kelompok_3_Anggota_3_ILP_Gangguan.ipynb`

Urutannya penting karena Anggota 3 membaca `Hasil_Anggota_2.xlsx` sebagai pembanding Tahap 2A, lalu menggabungkan ketiga file hasil anggota ke `Hasil_Optimasi_Kelompok_3_Gabungan.xlsx`. Path di notebook ditulis relatif terhadap folder proyek (`../../data`, `../../results`), jadi struktur folder di atas jangan diubah.

Sebagai alternatif, `notebooks/UAS_Optimasi_Kelompok_3_Gabungan.ipynb` menjalankan ketiga bagian itu sekaligus dalam satu notebook dan di akhir menyimpan `results/UAS_Optimasi_Kelompok_3_Hasil_Gabungan.zip`.

Semua biaya di notebook anggota ditulis dalam Rupiah (angka di dataset dalam ribu rupiah, lalu dikali 1000).

## Model

### Tahap 1: Assignment Problem

- **1A (normal):** 4 baterai ke 4 rute, minimasi $Z_1=\sum_i\sum_j c_{ij}x_{ij}$ dengan setiap baterai tepat satu rute dan setiap rute tepat satu baterai. Hasil diverifikasi manual dengan Metode Hungarian.
- **1B (gangguan, Skenario 3):** Baterai_2 masuk perawatan darurat. Ditambahkan baris **Dummy** dengan penalti rute tidak terlayani Rp500.000.

### Tahap 2: Integer Linear Programming ($T=160$ siklus)

Variabel: $y_t$ (ganti baterai), $z_t$ (Fast Charging), $C_t$ (kapasitas efektif, $C_0=100$).

$$\min Z_2=\sum_{t=1}^{T}\left(c^{norm}_t(1-z_t)+c^{fast}_t z_t+c^{rep}_t y_t\right)$$

- Dinamika kapasitas dengan Big-M ($M=100$) dan degradasi tambahan Fast Charging $\gamma=0{,}15$; kapasitas di-reset ke 100% saat penggantian
- Batas aman kapasitas $70\% \le C_t \le 100\%$
- Maksimal 2 kali penggantian
- Kuota Fast Charging 40% (64 siklus)
- **2B (Skenario 3)** menambah dua kendala:
  - Penggantian hanya pada siklus kelipatan 15
  - Tidak boleh Fast Charging dua siklus berturut-turut: $z_t+z_{t+1}\le 1$

## Ringkasan Hasil

| Tahap | Hasil utama | Biaya optimal |
|---|---|---:|
| 1A | 4 rute terlayani, ada 4 solusi optimal alternatif | Rp750.000 |
| 1B | Rute_D tidak terlayani (ditugaskan ke Dummy) | Rp975.000 (+30%) |
| 2A | Ganti baterai di siklus 75; 64 Fast / 96 Normal; kapasitas minimum 70,04% | Rp8.204.810 |
| 2B | Ganti di siklus 75; 64 Fast tanpa pasangan berturut-turut | Rp8.232.600 (+0,34%) |

Solver HiGHS membuktikan optimalitas pada Tahap 2A dan 2B. Semua kendala lolos pemeriksaan validasi (sheet `Validasi`).

Pada 2B biaya hanya naik Rp27.790. Siklus 75 sudah kelipatan 15, jadi jadwal bengkel tidak menggeser penggantian. Kenaikan biaya datang dari larangan Fast Charging berturut-turut: 2A memakai 61 pasangan Fast berturut-turut, dan pada 2B mode charging di 66 siklus berbeda dari 2A.

## Grafik

Semua file ada di `results/grafik_UAS_Kelompok3/`.

| No | File | Isi |
|---|---|---|
| 1-2 | `01_heatmap_biaya_normal.png`, `02_heatmap_biaya_gangguan.png` | Heatmap matriks biaya |
| 3-4 | `03_pasangan_normal.png`, `04_pasangan_gangguan.png` | Pasangan baterai-rute optimal |
| 5 | `05_perbandingan_biaya_tahap1.png` | Perbandingan biaya 1A vs 1B |
| 6 | `06_kapasitas_sebelum_optimasi.png` | Kapasitas tanpa intervensi |
| 7-8 | `07_kapasitas_optimal_2A.png`, `08_kapasitas_optimal_2B.png` | Kapasitas optimal |
| 9 | `09_perbandingan_kapasitas.png` | Kapasitas 2A vs 2B |
| 10 | `10_perbandingan_biaya_tahap2.png` | Biaya 2A vs 2B |
| 11 | `11_jumlah_mode_charging.png` | Jumlah mode charging |
| 12 | `12_jadwal_charging.png` | Jadwal charging per siklus |


## Anggota

| Peran | Nama | NIM |
|---|---|---|
| Anggota 1: Assignment Problem | Nadia Nafista | 23031554095 |
| Anggota 2: ILP Kondisi Normal | Dayinta Agustina Zanuel | 23031554042 |
| Anggota 3: ILP Kondisi Gangguan & Integrasi | Alisha Deana Tabina | 23031554244 |
