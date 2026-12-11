# Project 2 Fundamental Big Data — Analisis Kecelakaan Lalu Lintas AS (2016–2023)

Analisis pola spasial-temporal kecelakaan lalu lintas Amerika Serikat untuk menentukan lokasi dan jam prioritas intervensi keselamatan publik.

## Identitas Kelompok

- **Universitas / Program Studi:** Universitas Sumatera Utara — S1 Teknologi Informasi (Semester 5), Kom C
- **Mata Kuliah:** Fundamental Big Data (Project 2)
- **Dosen Pengampu:** Dr. Marischa Elveny, S.TI., M.Kom
- **Tema:** Tema 3 — Keselamatan Publik

| No | Nama Mahasiswa | NIM | Peran & Pembagian Tugas |
|---:|---|---|---|
| 1 | Aldrik Noel Sianipar | 241402049 | Koordinator proyek, akuisisi & validasi dataset Kaggle, perumusan masalah |
| 2 | Leondo Admiral Purba | 241402053 | Pipeline PySpark, audit kualitas data, cleaning & Parquet |
| 3 | Vincent Jose Andreas Christian Simbolon | 241402039 | EDA, statistik ringkas, 4 grafik EDA & audit kejujuran tren |
| 4 | Rafi Andara Nasution | 241402095 | Analisis temporal jam rawan & agregasi grid spasial `0,1°` |
| 5 | Wira Hari Pratama | 241402111 | Analisis hotspot Top 15, Peta 2 Wilayah Prioritas & peta interaktif Folium |
| 6 | Rohaya Hasibuan | 241402030 | Insight & rekomendasi (*Apa–Lalu kenapa–Lalu apa*), kajian etika, laporan PDF & presentasi |

## Ringkasan Temuan Utama

- **Pembersihan Big Data (PySpark 3.5.5):** `7.728.394` baris mentah (2,92 GB) → `7.185.903` baris bersih setelah menghapus `541.603` duplikat kejadian lintas sumber (`Start_Time`, `Start_Lat`, `Start_Lng`) dan anomali. Format Parquet memangkas ukuran 90,4% (menjadi `279,9` MB).
- **Konsentrasi Spasial:** Dari `33.657` sel grid (`0,1°` ≈ 11×11 km), 1% sel terpadat (`336` sel) menampung **45,17%** (`3.245.829` kasus), dan 15 sel teratas menampung **6,15%** (`442.256` kasus). Proporsi kasus berat (Severity 3–4) tertinggi di Top 15 terdapat di **Bronx, NY (35,26%)**.
- **Pola Temporal:** `84,41%` kecelakaan terjadi di hari kerja; **7 jam sibuk** (`07:00–09:59` & `15:00–18:59`) menampung **47,61%** (`3.421.029` kasus). Korelasi volume vs rata-rata jarak macet per jam negatif signifikan (`r = -0,448`, `p = 0,0282`).

## Struktur Repositori

- `Kelompok7_KeselamatanPublik_Project2BigData.ipynb` — Notebook utama pipeline PySpark, EDA, agregasi spasial-temporal, dan visualisasi
- `Kelompok7_KeselamatanPublik_Project2BigData.pdf` — Laporan lengkap Project 2
- `Kelompok7_KeselamatanPublik_Project2BigData.pptx` — Slide presentasi
- `peta_1_sebaran_interaktif.html` & `peta_2_prioritas_interaktif.html` — Peta interaktif Folium (dapat dibuka langsung di browser)
- `eda_4_grafik.png`, `peta_1_sebaran.png`, `peta_2_prioritas.png`, & `output_visualisasi/` — Grafik EDA, peta statis, `summary_metrics.json`, dan `top_15_hotspot.csv`
- `grid_kepadatan.csv` & `us_states.geojson` — Data hasil agregasi grid & batas wilayah negara bagian AS

## Dataset & Cara Menjalankan Ulang

File `US_Accidents_March23.csv` (~2,92 GB) dan folder hasil olahan `bersih.parquet/` (~280 MB) tidak disertakan di repositori (`.gitignore`) karena melebihi batas ukuran file GitHub.

- **Sumber Dataset:** [Kaggle — US Accidents (2016–2023)](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) (Sobhan Moosavi et al., 2019 — lisensi **CC BY-NC-SA 4.0**)

### Langkah Reproduksi

1. Unduh `US_Accidents_March23.csv` dari Kaggle dan simpan di root folder repositori ini.
2. Pastikan Java (JDK 11/17) dan Python sudah terpasang, lalu instal pustaka yang dibutuhkan:
   ```bash
   pip install pyspark pandas numpy scipy matplotlib seaborn folium jupyter
   ```
3. Jalankan seluruh sel di `Kelompok7_KeselamatanPublik_Project2BigData.ipynb` (folder `bersih.parquet/` dan seluruh file visualisasi akan di-generate ulang otomatis).
4. Untuk langsung melihat peta tanpa menjalankan notebook, buka `peta_1_sebaran_interaktif.html` atau `peta_2_prioritas_interaktif.html` di browser.
