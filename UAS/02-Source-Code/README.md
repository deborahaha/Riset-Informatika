# Source Code Eksperimen

Folder ini memuat notebook Google Colab `eksperimen_phishing_url.ipynb` yang menjalankan seluruh alur eksperimen secara luring (*zero-fetch*, tanpa request HTTP ke URL target).

## Alur Notebook
1. **Konfigurasi & Pemasangan Dependensi:** Mengatur parameter 5-*fold CV*, seed, dan *library* (`tldextract`, `scikit-learn`, `xgboost`, dll.).
2. **Audit Blok Data & Pembersihan:** Mendeteksi 96.005 baris anomali pada indeks `>= 555.186` (Blok 4* dan 5*), melakukan kanonisasi URL dan deduplikasi menjadi 422.734 baris bersih (`data_audit_segments.png`).
3. **Ekstraksi 34 Fitur Leksikal & Pengelompokan `eTLD+1`:** Parsing offline dengan `tldextract` (`include_psl_private_domains=False`) dan *hashing* group ID.
4. **Pelatihan & Evaluasi 5-Fold:** Perbandingan `StratifiedGroupKFold` (`eTLD+1`) vs `StratifiedKFold` pada 5 konfigurasi model (*Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, *SVM + TF-IDF Char*) beserta *threshold tuning* internal dan pengukuran latensi *Model-Only* vs *End-to-End*.
5. **Visualisasi, *Error Analysis* & Ekspor Artefak:** Menghasilkan grafik evaluasi (`roc_curve.png`, `pr_curve.png`, `confusion_matrix.png`, `perbandingan_metrik.png`, `feature_importance.png`, `latensi_perbandingan.png`), inspeksi FP/FN ter-*defang*, demo lokal terisolasi, dan ekspor CSV/GZ.
