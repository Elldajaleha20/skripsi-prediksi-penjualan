# Prediksi Penjualan Harian Restoran Tuang Sedana Menggunakan XGBoost

Repositori manajemen proyek skripsi: prediksi penjualan harian (horizon 7 hari) dengan fitur kalender dan promosi media sosial (Instagram).

## Struktur Folder

| Folder | Isi |
|---|---|
| `Raw/` | Data mentah sebelum preprocessing (omset harian, penjualan produk, rekap iklan Meta, rekap posting Instagram) |
| `Process/` | Data hasil preprocessing dan fitur siap model |
| `Notebook/` | Notebook Python (Google Colab): eksplorasi, preprocessing, pemodelan XGBoost/SARIMAX, evaluasi |
| `Reference/` | Paper penelitian terdahulu (minimal 5, maksimal 5 tahun terakhir) |
| `README.md` | Panduan penggunaan dan tautan dokumen (file ini) |

## Cara Penggunaan

1. Letakkan data mentah di `Raw/` (jangan diubah setelah masuk).
2. Jalankan notebook preprocessing di `Notebook/`; hasilnya disimpan ke `Process/`.
3. Jalankan notebook pemodelan untuk melatih dan mengevaluasi model.
4. Buka notebook di Google Colab: Colab > File > Open notebook > GitHub, lalu pilih repositori ini.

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

- Proposal / naskah skripsi:(https://docs.google.com/document/d/1u2UC3kInnYeIFABBLra8046LLbIA-yZ0/edit?usp=drive_link&ouid=108207368653618715542&rtpof=true&sd=true
- Folder Google Drive data:(https://drive.google.com/file/d/1EOjVOYB0kiqpw94sy7dkR0jnXmkiUkzL/view?usp=drive_link)
- Notebook Google Colab: (isi URL)
- Jadwal bimbingan: (isi URL)

## Catatan Data

Data omset adalah omset bersih. Tanggal 19 Maret 2026 adalah Hari Raya Nyepi (libur, restoran tutup). Data bersifat internal restoran, jadi repositori ini dijaga **Private**.

## Pembimbing dan Penulis

- Penulis: IMELDA JALEHA MEO :2301010603
- Dosen pembimbing: (isi nama)
