# Prediksi Penjualan Harian Restoran Tuang Sedana Menggunakan XGBoost

Repositori manajemen proyek skripsi: prediksi penjualan harian (horizon 7 hari) dengan fitur kalender dan promosi media sosial (Instagram).

## Struktur Folder

| Folder | Isi |
|---|---|
| `Raw/` | Data mentah sebelum preprocessing (omset harian, penjualan produk, rekap posting Instagram) |
| `Process/` | Data hasil preprocessing, fitur siap model, hasil evaluasi, dan gambar hasil |
| `Notebook/` | Notebook Python (Google Colab): eksplorasi, preprocessing, pemodelan XGBoost/SARIMAX, evaluasi |
| `Reference/` | Paper penelitian terdahulu (5 paper, maksimal 5 tahun terakhir) dan daftar referensi |
| `Readme/` | Cara penggunaan, urutan pengerjaan, dan catatan data (`cara_penggunaan.md`) |
| `README.md` | Ringkasan proyek, hasil awal, dan tautan dokumen (file ini) |

## Cara Penggunaan

Panduan lengkap ada di `Readme/cara_penggunaan.md`. Ringkasnya:

1. Letakkan data mentah di `Raw/` (jangan diubah setelah masuk) dan salin ke folder `SKRIPSI` di Google Drive.
2. Buka notebook di Google Colab: Colab > File > Open notebook > GitHub, lalu pilih repositori ini.
3. Jalankan notebook berurutan dari 01 sampai 05. Setiap notebook membaca berkas keluaran dari notebook sebelumnya (hasil preprocessing tersimpan di `Process/`).

## Alur Kerja Notebook

| No | Notebook | Fungsi |
|---|---|---|
| 1 | `01_eksplorasi_data.ipynb` | Visualisasi tren, pola mingguan, dan lonjakan omset |
| 2 | `02_preprocessing.ipynb` | Pembersihan data, penanda hari janggal dan libur, pembuatan fitur kalender dan riwayat penjualan |
| 3 | `03_model_xgboost.ipynb` | Pelatihan XGBoost dan perbandingan awal dengan baseline |
| 3b | `03b_model_fitur_promosi.ipynb` | Pembersihan rekap Instagram, pembuatan fitur promosi, dan perbandingan model tanpa dan dengan promosi |
| 4 | `04_pembanding_sarimax.ipynb` | Model pembanding SARIMAX dan baseline (validasi *rolling origin*) |
| 5 | `05_evaluasi.ipynb` | Evaluasi semua model (MAE, RMSE, WAPE, MAPE), plot prediksi vs aktual, dan analisis SHAP |

## Ringkasan Hasil Awal

Evaluasi dengan validasi *rolling origin* (12 minggu, 81 hari uji, rata-rata omset Rp8,8 juta per hari). Urut dari WAPE terkecil:

| Model | MAE (jt) | RMSE (jt) | WAPE (%) | MAPE (%) |
|---|---|---|---|---|
| SARIMAX | 1,22 | 1,53 | 13,82 | 14,88 |
| XGBoost dengan promosi | 1,23 | 1,55 | 14,00 | 15,23 |
| Rata-rata 4 minggu | 1,26 | 1,52 | 14,31 | 15,40 |
| XGBoost tanpa promosi | 1,27 | 1,59 | 14,45 | 15,87 |
| Naive lag7 | 1,39 | 1,72 | 15,85 | 16,66 |

Catatan:
- Perbedaan antarmodel kecil, sehingga hasil ini bersifat awal dan tidak menunjukkan keunggulan yang tegas dari satu model.
- Fitur promosi memperbaiki XGBoost sedikit (WAPE 14,45% menjadi 14,00%), tetapi tidak menunjukkan hubungan sebab-akibat.
- Analisis SHAP menunjukkan hari dalam seminggu dan omset 7 hari sebelumnya sebagai fitur dengan kontribusi terbesar.
- Parameter SARIMAX tidak dituning. Dua versi XGBoost disusun setelah melihat hasil uji, sehingga hasilnya cenderung sedikit optimis.

File hasil: `Process/hasil_evaluasi_akhir.csv`, `Process/plot_prediksi_vs_aktual.png`, `Process/shap_ringkasan.png`.

## Tautan Dokumen

- Proposal / naskah skripsi: [Buka dokumen](https://docs.google.com/document/d/1u2UC3kInnYeIFABBLra8046LLbIA-yZ0/edit?usp=sharing)
- Folder Google Drive data: ([LINK_FOLDER_DRIVE](https://drive.google.com/drive/folders/1iSLNoD5180mJfY0TvH11byrfqdP22vq6?usp=sharing))
- Notebook: [Buka folder Notebook di GitHub](https://github.com/Elldajaleha20/skripsi-prediksi-penjualan/tree/main/Notebook)
- Jadwal bimbingan: (isi URL)

Buka tiap notebook langsung di Google Colab:

| Notebook | Buka di Colab |
|---|---|
| 01_eksplorasi_data | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/01_eksplorasi_data.ipynb) |
| 02_preprocessing | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/02_preprocessing.ipynb) |
| 03_model_xgboost | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/03_model_xgboost.ipynb) |
| 03b_model_fitur_promosi | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/03b_model_fitur_promosi.ipynb) |
| 04_pembanding_sarimax | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/04_pembanding_sarimax.ipynb) |
| 05_evaluasi | [Buka](https://colab.research.google.com/github/Elldajaleha20/skripsi-prediksi-penjualan/blob/main/Notebook/05_evaluasi.ipynb) |
  
- Jadwal bimbingan: (isi URL)

## Catatan Data

- Periode data omset: 9 Oktober 2025 – 30 September 2026 (356 hari). Data omset adalah omset bersih.
- 19 Maret 2026 adalah Hari Raya Nyepi (libur, restoran tutup).
- Hari dengan omset tidak wajar ditandai dan tidak dipakai melatih maupun menguji model: 8 Desember 2025, 22 dan 23 September 2026, serta 30 September 2026.
- Fitur promosi hanya berasal dari rekap posting Instagram (termasuk kolaborasi konten kreator). Iklan berbayar Meta tidak dipakai karena laporan iklan hanya tersedia bulanan.
- Data berasal dari catatan internal restoran dan digunakan untuk keperluan akademik (skripsi).

## Pembimbing dan Penulis

- Penulis: Imelda Jaleha Meo (2301010603)
- Dosen pembimbing: (isi nama)
