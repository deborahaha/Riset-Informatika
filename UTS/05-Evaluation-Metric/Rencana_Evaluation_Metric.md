# Rencana Evaluation Metric

Karena distribusi kelas pada dataset bersih tidak seimbang (**89,75% *benign*** vs **10,25% *phishing***, rasio sekitar `8,76 : 1`), evaluasi tidak bertumpu pada *Accuracy* saja, melainkan memprioritaskan performa deteksi kelas minoritas.

> **Konvensi Kelas Positif:** Kelas ***phishing* (`1`)** ditetapkan sebagai kelas positif (`pos_label=1`).
> * **TP (True Positive):** URL *phishing* (`1`) berhasil dideteksi sebagai *phishing* (`1`).
> * **FN (False Negative):** URL *phishing* (`1`) lolos dan diprediksi sebagai *benign* (`0`).
> * **FP (False Positive):** URL *benign* (`0`) salah ditandai sebagai *phishing* (`1`).
> * **TN (True Negative):** URL *benign* (`0`) tepat diprediksi sebagai *benign* (`0`).

## 1. Metrik Utama Klasifikasi (Confusion Matrix & Kurva)
* **PR-AUC (*Precision–Recall Area Under Curve*):** Metrik utama evaluasi karena lebih sensitif terhadap kinerja pada kelas minoritas (*phishing*) dibanding ROC-AUC saat data timpang.
* **ROC-AUC:** Mengukur kemampuan peringkat model memisahkan skor kelas *benign* dan *phishing* lintas berbagai ambang batas (*threshold*).
* **Accuracy:** Persentase seluruh prediksi yang tepat.
  $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
* **Precision (Kelas *Phishing*):** Ketepatan model saat menandai URL sebagai *phishing*.
  $$\text{Precision} = \frac{TP}{TP + FP}$$
* **Recall / Sensitivity (Kelas *Phishing*):** Proporsi URL *phishing* yang berhasil ditangkap model.
  $$\text{Recall} = \frac{TP}{TP + FN}$$
* **F1-Score (F1 Tuned):** Rata-rata harmonik *Precision* dan *Recall* pada *threshold* optimal hasil pencarian internal validasi.
  $$\text{F1-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$
* **FPR (*False Positive Rate*) & FNR (*False Negative Rate*):** Memantau tingkat salah alarm terhadap situs aman serta persentase *phishing* yang terlewat.
  $$\text{FPR} = \frac{FP}{FP + TN}, \qquad \text{FNR} = \frac{FN}{FN + TP}$$

## 2. Protokol Validasi & Threshold Tuning
* **Evaluasi Utama (`Group Split eTLD+1`):** 5-*fold* `StratifiedGroupKFold` berbasis `eTLD+1` (`tldextract`, `include_psl_private_domains=False`) agar tidak ada domain yang bocor antara data latih dan data uji.
* **Pembanding Diagnostik (`Random Split`):** 5-*fold* `StratifiedKFold` untuk mengukur seberapa besar *domain leakage* menggelembungkan metrik evaluasi.
* **Threshold Tuning Tanpa Kebocoran Uji:** Ambang batas F1 ditentukan secara internal pada subset validasi tiap *fold* sebelum diterapkan ke data uji. Perlu diperhatikan bahwa keluarga SVM menghasilkan skor *margin* (`decision_function`), sedangkan model pohon menghasilkan probabilitas (`predict_proba`), sehingga skala *threshold* antar-keluarga model tidak identik.

## 3. Analisis Kesalahan & Benchmark Efisiensi
* ***Error Analysis* Ter-defang:** Inspeksi sampel *False Positive* dan *False Negative* paling ekstrem menggunakan URL aman hasil *defanging* (`hxxp[://]`, `[.]`, `[@]`) untuk memetakan keterbatasan leksikal (mis. *bare domain* atau kata kunci autentikasi pada situs resmi).
* **Latensi Inferensi (ms / 1.000 URL):** Memisahkan dua skenario pengukuran secara setara (*apple-to-apple*):
  1. **Model-Only:** Waktu prediksi dari matriks fitur siap pakai.
  2. **End-to-End:** Waktu total dari string URL mentah hingga prediksi (termasuk parsing, ekstraksi 34 fitur, dan/atau transformasi TF-IDF).
