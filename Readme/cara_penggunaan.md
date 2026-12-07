# Cara Penggunaan

Proyek: Prediksi Penjualan Harian Restoran Tuang Sedana Menggunakan XGBoost dengan Fitur Kalender dan Promosi Media Sosial.

## Ringkasan Proyek

Memprediksi omset bersih harian restoran untuk 7 hari ke depan memakai XGBoost dengan fitur kalender, riwayat penjualan, dan aktivitas promosi Instagram. Model dibandingkan dengan baseline (naive musiman dan rata-rata empat minggu) dan SARIMAX.

## Urutan Pengerjaan

| Tahap | Berkas | Keterangan |
|---|---|---|
| 1 | `Raw/` | Data mentah dari Majoo (omset harian, penjualan produk) dan rekap posting Instagram |
| 2 | `Notebook/01_eksplorasi_data.ipynb` | Eksplorasi dan visualisasi data |
| 3 | `Notebook/02_preprocessing.ipynb` | Pembersihan data dan pembuatan fitur, hasil: `Process/data_fitur.csv` |
| 4 | `Notebook/03_model_xgboost.ipynb` | Pelatihan XGBoost dan perbandingan awal dengan baseline |
| 5 | `Notebook/03b_model_fitur_promosi.ipynb` | Fitur promosi Instagram, hasil: `Process/data_sosmed_bersih.csv`, `Process/data_fitur_promosi.csv` |
| 6 | `Notebook/04_pembanding_sarimax.ipynb` | Model pembanding SARIMAX dan baseline |
| 7 | `Notebook/05_evaluasi.ipynb` | Evaluasi (MAE, RMSE, WAPE, MAPE), plot, dan SHAP, hasil: `Process/hasil_evaluasi_akhir.csv` |

## Cara Menjalankan (Google Colab)

1. Siapkan folder `SKRIPSI` di Google Drive dan isi dengan berkas dari `Raw/` dan `Process/`.
2. Buka notebook di Colab: **File > Open notebook > GitHub**, lalu pilih repositori ini.
3. Jalankan sel dari atas ke bawah (**Runtime > Run all**).
4. Jalankan notebook secara berurutan: 01, 02, 03, 03b, 04, 05. Setiap notebook membaca berkas keluaran dari notebook sebelumnya.

## Tautan Dokumen

## Tautan Dokumen

- Naskah proposal: [Buka dokumen](https://docs.google.com/document/d/1u2UC3kInnYeIFABBLra8046LLbIA-yZ0/edit?usp=sharing)
- Folder Google Drive: [Buka folder]([LINK_FOLDER_DRIVE](https://drive.google.com/drive/folders/1iSLNoD5180mJfY0TvH11byrfqdP22vq6?usp=sharing))
- Notebook: [Buka folder Notebook di GitHub](https://github.com/Elldajaleha20/skripsi-prediksi-penjualan/tree/main/Notebook)
- Jadwal bimbingan: (isi URL)

## Catatan Data

- Periode data omset: 9 Oktober 2025 – 30 September 2026 (356 hari). Data omset adalah omset bersih.
- 19 Maret 2026 adalah Hari Raya Nyepi (restoran tutup), diberi penanda khusus.
- Hari dengan omset tidak wajar ditandai dan tidak dipakai melatih maupun menguji model: 8 Desember 2025, 22 dan 23 September 2026, serta 30 September 2026.
- Fitur promosi hanya berasal dari rekap posting Instagram (termasuk kolaborasi konten kreator). Iklan berbayar Meta tidak dipakai karena laporan iklan hanya tersedia bulanan.
- Data berasal dari catatan internal restoran dan digunakan untuk keperluan akademik (skripsi).
