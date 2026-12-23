# Dataset & Artefak Hasil Eksperimen

## Sumber Dataset Asli
* **Nama:** *Malicious URLs Dataset* (Manu Siddhartha, 2021)
* **Tautan Kaggle:** https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset
* **Catatan Keamanan:** File mentah `malicious_phish.csv` (651.191 baris) **tidak diunggah** ke repositori ini karena memuat tautan *phishing* aktif.

## Daftar File di Folder Ini
1. `phishing_features_cleaned.csv.gz` — Dataset fitur numerik hasil pembersihan & ekstraksi (**422.734 baris bersih**: 379.400 *benign* / 43.334 *phishing*, **34 fitur leksikal & struktural**, tanpa string URL aktif). Dikompresi `.csv.gz` (~9,24 MB) agar memenuhi batas unggah web GitHub (25 MB).
2. `hasil_eksperimen_summary.csv` — Ringkasan metrik rata-rata dan simpangan baku (Mean ± 1 SD) 5-*fold CV* untuk skema *Group Split* (`eTLD+1`) dan *Random Split* pada seluruh 5 model.
3. `hasil_eksperimen_per_fold.csv` — Rincian skor mentah per *fold* (Fold 1–5) untuk keperluan audit ulang dan uji reproduksibilitas.
