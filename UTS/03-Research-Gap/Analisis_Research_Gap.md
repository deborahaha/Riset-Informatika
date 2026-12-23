# Analisis Research Gap

## 1. Pemetaan Penelitian Terdahulu

| No | Penulis & Tahun | Jurnal (DOI) | Fokus, Dataset & Metode | Keterbatasan (*Research Gap*) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Rahmawati et al. (2026) | *JAIC*, 10(5), 4237–4249 (`10.30871/jaic.v10i5.14070`) | Kaggle *Malicious URLs Dataset*; fitur leksikal diperkaya pada *Random Forest* (akurasi 95,47%), *XGBoost* (97,86%), dan CNN-LSTM (98,59%) dengan *stratified 5-fold CV* dan PR-AUC. | Tidak melaporkan pengelompokan domain (`eTLD+1`) untuk mengukur *domain leakage* maupun audit blok label tertukar pada indeks `>= 555.186` *(konfirmasi kembali pada PDF penuh)*. |
| 2 | Alharbi, Bayousef, & Almisbahi (2026) | *IJEECS*, 43(3), 908–927 (`10.11591/ijeecs.v43.i3.pp908-927`) | 56.369 URL *phishing* & 39.367 *legitimate* (Kaggle & Mendeley); 40 fitur rekayasa URL + *XGBoost* (akurasi 98%). | Tidak mengevaluasi kombinasi hibrida dengan TF-IDF *character n-gram*, tidak membandingkan skema *Random Split* vs *Group Split* (`eTLD+1`), dan terbatas pada fitur URL tanpa konten halaman. |
| 3 | Gabriel, Sari, & Junaidi (2026) | *bit-Tech*, 9(1), 51–62 (`10.32877/bt.v9i1.3788`) | URL dari Kaggle & GitHub; validasi, normalisasi, deduplikasi, TF-IDF *character n-gram* + *Complement Naive Bayes*. | Berfokus pada *Complement Naive Bayes* tanpa uji komparatif terhadap *Linear SVM* / model hibrida leksikal+TF-IDF, tanpa *group split* `eTLD+1`, serta belum menyertakan sinyal kontekstual. |
| 4 | Krisanti & Umam (2026) | *Sistemasi*, 15(5), 1721–1730 (`10.32520/stmsi.v15i5.6345`) | 49.750 URL terbinarisasi (*phishing* vs *non-phishing*); TinyBERT (akurasi 0,9925; *recall* 0,9512; F1 0,9387) vs SVM *char n-gram*, RF leksikal, dan Char-CNN (*stratified* 70–15–15% & kurva ROC/PR). | Menggunakan subset 49.750 URL dengan *stratified split* acak (bukan `StratifiedGroupKFold` `eTLD+1`), tanpa model hibrida SVM + fitur leksikal dan tanpa benchmark latensi *End-to-End*. |
| 5 | Duarte et al. (2025) | *IEEE Access*, Vol. 13 (`10.1109/ACCESS.2025.3599454`) | 211.659 URL (monitoring SSL & domain terparkir); LightGBM (*recall* 96,02%, akurasi 97,28%) dengan *10-fold CV* pada dataset seimbang. | Evaluasi memakai distribusi kelas seimbang dan *10-fold CV* standar, bukan skenario *imbalanced* murni *zero-fetch* dengan PR-AUC dan pemisahan grup `eTLD+1`. |

## 2. Landasan Metodologis Evaluasi
* **Ketidakseimbangan kelas & pemilihan PR-AUC:** He & Garcia (2009) serta Saito & Rehmsmeier (2015) menegaskan bahwa kurva *Precision–Recall* (PR-AUC) jauh lebih informatif dibanding *Accuracy* atau ROC-AUC saja ketika kelas positif minoritas (10,25% *phishing*).
* ***Data Leakage* & Reproduksibilitas:** Kapoor & Narayanan (2023) menunjukkan bagaimana kebocoran informasi antar-partisi data menggelembungkan skor evaluasi dan menurunkan reliabilitas kesimpulan model *machine learning*.

## 3. Posisi & Kontribusi Riset Ini
Penelitian ini mengisi celah tersebut dalam satu protokol *zero-fetch* yang dapat direproduksi pada `malicious_phish.csv` (Siddhartha, 2021):
1. **Audit integritas blok data sebelum pelatihan:** Mengidentifikasi dan membuang 96.005 baris anomali label (indeks `>= 555.186`, Blok 4* & 5*) hingga tersisa 422.734 URL bersih (89,75% *benign* vs 10,25% *phishing*).
2. **Kuantifikasi *Domain Leakage Gap* lintas 5 model:** Membandingkan secara berpasangan 5-*fold* `StratifiedKFold` (*Random Split*) dan 5-*fold* `StratifiedGroupKFold` berbasis `eTLD+1` (*Group Split*) pada *Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, dan hibrida *SVM + TF-IDF Char*.
3. **Evaluasi *trade-off* latensi *Model-Only* vs *End-to-End*:** Membuktikan bahwa meskipun model hibrida unggul pada PR-AUC (`0,8791 ± 0,0107`) dan F1 Tuned (`0,7784 ± 0,0167`), beban *parsing* dan ekstraksi fitur menaikkan latensi *End-to-End* ke `171,35 ms/1.000 URL` dibanding *XGBoost* (`64,01 ms/1.000 URL`), disertai *error analysis* berbasis URL ter-*defang*.
