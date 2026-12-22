# Proposal Penelitian: Deteksi URL Phishing Berbasis Fitur Leksikal dan TF-IDF Karakter dengan Evaluasi Anti-Domain Leakage (eTLD+1)

* **Penulis:** Deborah Christian Lewi
* **NPM:** 23081010050
* **Program Studi:** Informatika
* **Mata Kuliah:** Riset Informatika

## 1. Latar Belakang
Serangan *phishing* berbasis URL tetap menjadi vektor ancaman siber yang signifikan. Pendekatan deteksi URL *phishing* di sisi klien atau *gateway* sering kali dituntut untuk bekerja cepat tanpa membuka konten halaman web secara langsung (*zero-fetch* / tanpa koneksi internet ke target), guna menghindari risiko eksekusi *exploit* dan latensi jaringan.

Dalam praktik evaluasi pembelajaran mesin pada dataset URL publik, pembagian data acak (*Random Split*) berpotensi menimbulkan *domain leakage*, yaitu ketika URL dari domain atau *eTLD+1* yang sama muncul di data latih sekaligus data uji. Kondisi tersebut dapat menggelembungkan metrik evaluasi dan menyamarkan ketidakstabilan generalisasi lintas domain baru. Selain itu, dataset publik seperti *Malicious URLs Dataset* (`malicious_phish.csv`) juga memerlukan audit integritas label sebelum dipakai melatih model.

## 2. Rumusan Masalah
1. Bagaimana kualitas integritas label dan struktur blok indeks pada `malicious_phish.csv` sebelum digunakan untuk klasifikasi biner *benign* vs *phishing*?
2. Seberapa besar perbedaan performa (*domain leakage gap*) antara evaluasi *Random Split* dan *StratifiedGroupKFold* berbasis `eTLD+1` pada lima konfigurasi model?
3. Bagaimana kombinasi 34 fitur leksikal/struktural dan representasi TF-IDF karakter memengaruhi akurasi (PR-AUC, ROC-AUC, F1 Tuned) serta latensi inferensi *Model-Only* dan *End-to-End*?

## 3. Tujuan Penelitian
* Melakukan audit data kuantitatif dan pembersihan anomali label pada `malicious_phish.csv` secara lokal tanpa mengambil konten web aktif.
* Mengevaluasi lima pendekatan klasifikasi (*Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, dan *SVM + TF-IDF Char*) menggunakan skema 5-*fold* *Random Split* dan *Group Split* (`eTLD+1`).
* Menganalisis *trade-off* antara ketahanan generalisasi lintas domain, *threshold tuning*, analisis kesalahan (*error analysis* dengan *defang*), dan latensi per 1.000 URL.

## 4. Ruang Lingkup & Metodologi Singkat
* **Dataset:** Kaggle *Malicious URLs Dataset* (`malicious_phish.csv`, 651.191 baris mentah), difokuskan pada klasifikasi biner *benign* (0) vs *phishing* (1) setelah audit dan pembuangan blok anomali.
* **Rekayasa Fitur:** 34 fitur leksikal/struktural berbasis parser `eTLD+1` luring (`tldextract`, `include_psl_private_domains=False`) serta representasi TF-IDF karakter untuk model hibrida.
* **Validasi:** 5-*fold* `StratifiedGroupKFold` (pengelompokan `eTLD+1`) dibandingkan dengan 5-*fold* `StratifiedKFold`, dengan *threshold tuning* internal pada validasi.
* **Batasan:** Evaluasi dilakukan pada satu dataset publik secara luring tanpa *fetching* konten HTML/DOM maupun uji lintas-dataset eksternal.
