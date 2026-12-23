# Presentasi Riset: Deteksi URL Phishing Berbasis Fitur Leksikal & TF-IDF Karakter (Evaluasi Anti-Domain Leakage eTLD+1)

* **Penyaji:** Deborah Christian Lewi (NPM: 23081010050)
* **Program Studi:** Informatika

---

## Slide 1 — Judul & Identitas
* **Judul:** Deteksi URL *Phishing* Tanpa Membuka Konten Web: Audit Data & Evaluasi *Anti-Domain Leakage* (`eTLD+1`)
* **Nama / NPM:** Deborah Christian Lewi / 23081010050
* **Dataset:** *Malicious URLs Dataset* (`malicious_phish.csv`, Kaggle — Manu Siddhartha, 2021)

## Slide 2 — Latar Belakang & Rumusan Masalah
* Pemeriksaan URL *zero-fetch* penting agar aman dari *exploit* dan hemat latensi jaringan.
* **Dua masalah evaluasi umum:** anomali label pada dataset publik dan *domain leakage* saat memakai *Random Split*.
* **Rumusan masalah:** seberapa besar anomali label, *leakage gap* antar-split, dan *trade-off* akurasi vs latensi *End-to-End*?

## Slide 3 — Metodologi & Alur Riset
1. **Audit & Pembersihan:** Cek blok indeks → buang anomali → kanonisasi & deduplikasi URL.
2. **Ekstraksi Fitur Lokal:** 34 fitur leksikal/struktural + `tldextract` offline (`include_psl_private_domains=False`).
3. **5-Fold Cross-Validation:** `StratifiedGroupKFold` (`eTLD+1`) vs `StratifiedKFold` (*Random Split*).
4. **5 Model:** Linear SVM, Random Forest, XGBoost, TF-IDF Char Only, dan SVM + TF-IDF Char.
5. **Evaluasi Lengkap:** PR-AUC (utama), ROC-AUC, F1 Tuned internal, *error analysis* (*defang*), dan latensi *Model-Only* vs *End-to-End*.

## Slide 4 — Temuan Audit Dataset
* Data mentah: **651.191 baris**.
* Dibuang karena anomali (indeks `>= 555.186`, Blok 4* & 5*): **96.005 baris (14,74%)**.
* Disaring lainnya (kelas non-biner, duplikat, karakter rusak): **132.452 baris**.
* **Dataset bersih:** **422.734 URL** — **379.400 *benign* (89,75%)** vs **43.334 *phishing* (10,25%)**, rasio `8,76 : 1`.
* *(Tampilkan visual: `data_audit_segments.png`)*

## Slide 5 — Bukti Domain Leakage (Random vs Group Split)
* Seluruh 5 model **turun** di *Group Split eTLD+1* dengan *error bar* (SD) lebih lebar:
  * **Linear SVM:** PR-AUC `0,618` → `0,596` (`−0,022`) | F1 `0,546` → `0,537`
  * **Random Forest:** PR-AUC `0,771` → `0,698` (`−0,073`) | F1 `0,664` → `0,614`
  * **XGBoost:** PR-AUC `0,807` → `0,739` (`−0,068`) | F1 `0,704` → `0,633`
  * **TF-IDF Char Only:** PR-AUC `0,923` → `0,850` (`−0,073`) | F1 `0,835` → `0,754`
  * **SVM + TF-IDF Char:** PR-AUC **`0,932` → `0,879`** (`−0,053`) | F1 **`0,843` → `0,778`**
* *(Tampilkan visual: `perbandingan_metrik.png`)*

## Slide 6 — Performa Model Terbaik (SVM + TF-IDF Char)
* **Group PR-AUC:** `0,879` (`0,8791`)
* **Group F1 Tuned:** `0,778` (`0,7784`)
* **False Positive Rate (FPR):** `1,89%`
* Fitur karakter + 34 fitur struktural mengungguli semua model tabular murni dan TF-IDF saja (`+0,029` PR-AUC vs TF-IDF Char Only).
* *(Tampilkan visual: `roc_curve.png`, `pr_curve.png`, `confusion_matrix.png`, `feature_importance.png`)*

## Slide 7 — Trade-off Latensi (Model-Only vs End-to-End)
* Pengukuran setara pada *Group Split* (ms / 1.000 URL):
  * **SVM + TF-IDF Char:** `0,25 ms` (*Model-Only*) vs **`171,35 ms`** (*End-to-End*)
  * **TF-IDF Char Only:** `0,19 ms` vs `108,37 ms`
  * **Random Forest:** `10,58 ms` vs `74,40 ms`
  * **Linear SVM:** `0,11 ms` vs `71,63 ms`
  * **XGBoost:** `4,56 ms` vs **`64,01 ms`** *(tercepat End-to-End)*
* **Implikasi:** *Model-Only* tidak mencerminkan biaya riil; **XGBoost** unggul untuk penyaringan cepat, **SVM + TF-IDF Char** unggul untuk akurasi puncak.
* *(Tampilkan visual: `latensi_perbandingan.png`)*

## Slide 8 — Keterbatasan & Error Analysis
* *Error analysis* dilakukan pada URL ter-*defang* (aman tidak aktif): *[masukkan 2–3 contoh FP/FN utama dari output Colab]*.
* Keterbatasan: `include_psl_private_domains=False` pada `tldextract`, uji terbatas pada satu dataset publik, dan *overhead* ekstraksi fitur Python.

## Slide 9 — Kesimpulan & Peluang Pengembangan
* Audit data + *Group Split eTLD+1* wajib diterapkan agar klaim performa deteksi *phishing* tidak terinflasi.
* **Juara akurasi:** SVM + TF-IDF Char (PR-AUC `0,879`, F1 `0,778`, FPR `1,89%`).
* **Juara kecepatan E2E:** XGBoost (`64,01 ms / 1.000 URL`).
* **Langkah lanjut:** uji `include_psl_private_domains=True`, optimasi *pipeline* ekstraksi fitur, dan uji lintas-dataset terbaru.
