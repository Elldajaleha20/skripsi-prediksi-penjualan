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
| 1 | `01_eksplorasi_data.ipynb` | Visualisasi tren, pola mingguan, lonjakan |
| 2 | `02_preprocessing.ipynb` | Pembersihan, kalender lengkap, fitur lag/kalender/promosi |
| 3 | `03_model_xgboost.ipynb` | Pelatihan dan tuning XGBoost |
| 4 | `04_pembanding_sarimax.ipynb` | Model pembanding dan baseline naive |
| 5 | `05_evaluasi.ipynb` | MAE, RMSE, MAPE, plot prediksi vs aktual |

## Tautan Dokumen

- Proposal / naskah skripsi:[ ](https://docs.google.com/document/d/1u2UC3kInnYeIFABBLra8046LLbIA-yZ0/edit?usp=drive_link&ouid=108207368653618715542&rtpof=true&sd=true)
- Folder Google Drive data: [(isi URL)](https://drive.google.com/file/d/1EOjVOYB0kiqpw94sy7dkR0jnXmkiUkzL/view?usp=drive_link)
- Notebook Google Colab: (isi URL)
- Jadwal bimbingan: (isi URL)

## Catatan Data

Data omset adalah omset bersih. Tanggal 19 Maret 2026 adalah Hari Raya Nyepi (libur, restoran tutup). Data bersifat internal restoran, jadi repositori ini dijaga **Private**.

## Pembimbing dan Penulis

- Penulis: IMELDA JALEHA MEO :2301010603
- Dosen pembimbing: (isi nama)
