# Riset Informatika: AUDIT INTEGRITAS DATA DAN EVALUASI ANTI-DOMAIN LEAKAGE (eTLD+1) PADA DETEKSI URL PHISHING BERBASIS FITUR LEKSIKAL DAN TF-IDF KARAKTER

Repositori ini berisi dokumentasi lengkap tugas **UTS**, **UAS**, dan **Belajar Mandiri** mata kuliah Riset Informatika.

## Identitas Mahasiswa
* **Nama:** Deborah Christian Lewi
* **NPM:** 23081010050
* **Program Studi:** Informatika
* **Topik Riset:** Audit Data & Evaluasi *Anti-Domain Leakage* (Group Split eTLD+1) pada Deteksi URL *Phishing*

## Ringkasan Temuan Utama (5-Fold Cross-Validation)
* **Audit Dataset (`malicious_phish.csv`):** Dari **651.191** baris mentah, ditemukan **96.005** baris anomali (`14,74%`) pada indeks `>= 555.186` (label *benign* dan *phishing* tertukar serta karakter rusak). Setelah pembuangan anomali, kanonisasi URL, dan deduplikasi, diperoleh **422.734** URL bersih (**379.400** *benign* / `89,75%` vs **43.334** *phishing* / `10,25%`).
* **Model Terbaik (Group Split eTLD+1):** **SVM + TF-IDF Char** meraih **PR-AUC `0,879 ± 0,011`**, **ROC-AUC `0,978 ± 0,003`**, dan **F1 Tuned `0,778 ± 0,017`**.
* **Bukti *Domain Leakage* (Random vs Group Split):** Evaluasi *Random Split* menggelembungkan PR-AUC di seluruh model (`+0,022` hingga `+0,073`) serta menyamarkan varians antar-*fold*.
* **Trade-off Latensi (Group Split, Mean ± 1 SD):** Secara *Model-Only*, **SVM + TF-IDF Char** sangat cepat (`0,25 ms / 1.000 URL`), namun latensi *End-to-End* dari URL mentah mencapai `171,35 ms / 1.000 URL`. Sebaliknya, **XGBoost** memiliki latensi *End-to-End* terendah (`64,01 ms / 1.000 URL`).

| Model | Group PR-AUC | Random PR-AUC | Group ROC-AUC | Group F1 Tuned | Model-Only (ms/1k) | End-to-End (ms/1k) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Linear SVM** | 0,596 | 0,618 | 0,901 | 0,537 | 0,11 | 71,63 |
| **Random Forest** | 0,698 | 0,771 | 0,932 | 0,614 | 10,58 | 74,40 |
| **XGBoost** | 0,739 | 0,807 | 0,940 | 0,633 | 4,56 | **64,01** |
| **TF-IDF Char Only** | 0,850 | 0,923 | 0,969 | 0,754 | 0,19 | 108,37 |
| **SVM + TF-IDF Char** | **0,879** | **0,932** | **0,978** | **0,778** | 0,25 | 171,35 |

## Peluang Pengembangan
* Menguji `include_psl_private_domains=True` pada `tldextract` agar platform *hosting* bersama (seperti `blogspot.com` atau `000webhostapp.com`) tidak menyatu dalam satu `reg_domain`.
* Mengoptimalkan ekstraksi fitur *End-to-End* (mis. vektorisasi/kompilasi *regex* dan *caching* TF-IDF per *fold*) untuk menurunkan latensi **SVM + TF-IDF Char**.
* Menambahkan validasi eksternal (*cross-dataset testing*) pada feed URL *phishing* terbaru untuk menguji ketahanan model terhadap perubahan taktik penyerang.

## Struktur Repositori
* **`UTS/`**: Dokumen perencanaan awal (*Proposal Penelitian, Dataset Rencana, Research Gap, Research Mind Map,* dan *Rencana Evaluation Metric*).
* **`UAS/`**: Dataset numerik bersih, *source code* Google Colab (`eksperimen_phishing_url.ipynb`), draf paper beserta 7 grafik 300 DPI, dan materi presentasi.

## Sumber Dataset & Referensi
* **Dataset:** *Malicious URLs Dataset* (Manu Siddhartha, 2021) — [Kaggle](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset)
* **Referensi Pendukung:** Daftar jurnal terkait deteksi URL *phishing* berbasis fitur leksikal/karakter dan isu *data leakage* tersedia di `UTS/03-Research-Gap/Analisis_Research_Gap.md`.
