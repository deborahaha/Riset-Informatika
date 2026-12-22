```markdown
# Rencana Metrik Evaluasi & Protokol Validasi

## 1. Metrik Utama
* **PR-AUC (*Precision–Recall Area Under Curve*):** Metrik utama karena distribusi kelas tidak seimbang (**89,75% *benign*** vs **10,25% *phishing***).
* **ROC-AUC:** Mengukur daya pisah peringkat skor antar-kelas secara keseluruhan.
* **F1 Tuned:** Skor F1 setelah *threshold tuning* internal pada validasi (memperhatikan perbedaan skala skor *margin* `decision_function` pada SVM vs probabilitas `predict_proba` pada model pohon).
* **Confusion Matrix, FPR, & FNR:** Memantau keseimbangan antara *false alarm* pada URL aman dan *phishing* yang lolos.

## 2. Protokol Anti-Leakage
* **5-Fold `StratifiedGroupKFold` (`eTLD+1`):** Seluruh URL dengan `eTLD+1` yang sama berada pada satu *fold* agar kemampuan generalisasi ke domain baru terukur.
* **Pembanding *Random Split*:** 5-*fold* `StratifiedKFold` dipakai sebagai kontrol diagnostik untuk mengukur besar inflasi skor akibat *domain leakage*.

## 3. Analisis Kesalahan & Efisiensi
* ***Error Analysis*:** Inspeksi kasus *False Positive* dan *False Negative* paling ekstrem menggunakan URL ter-*defang* (`hxxp[://]`, `[.]`, `[@]`) serta pengamatan pola seperti *bare domain* atau kemunculan kata kunci autentikasi/merek.
* **Benchmark Latensi (ms / 1.000 URL):** Memisahkan pengukuran **Model-Only** (matriks siap pakai) dan **End-to-End** (dari string URL mentah) agar perbandingan antar-arsitektur setara.
