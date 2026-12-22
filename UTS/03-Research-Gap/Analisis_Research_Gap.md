# Analisis Research Gap

## 1. Pemetaan Penelitian Terdahulu (Kategoris)
| Kelompok Pendekatan | Fokus Utama Literatur | Keterbatasan Umum |
| :--- | :--- | :--- |
| **Deteksi Berbasis Fitur Leksikal / Tabular** | Memanfaatkan panjang URL, rasio karakter, entropi, dan *host features* dengan *tree ensemble* atau SVM. | Sering kurang menangkap pola sub-string obfuskasi halus pada URL panjang atau variasi *path*. |
| **Deteksi Berbasis N-gram / Karakter (TF-IDF)** | Menangkap pola morfologi URL secara langsung tanpa daftar aturan manual yang kaku. | Rentan menghafal artefak domain/kampanye spesifik bila tidak dipadukan dengan fitur struktural. |
| **Evaluasi Klasifikasi URL Publik** | Melaporkan akurasi/ROC-AUC tinggi pada pembagian acak (*random train/test split*). | *Domain leakage* antar-split sering tidak diaudit, dan anomali label pada dataset *crowdsourced* jarang dipisahkan secara eksplisit. |

## 2. Celah Riset (Research Gap) yang Dituju
1. **Audit Blok Label Tertukar Sebelum Pelatihan:** Banyak eksperimen cepat langsung memakai seluruh baris `malicious_phish.csv` tanpa memverifikasi pergeseran distribusi antar-blok indeks.
2. **Kuantifikasi *Domain Leakage Gap* Lintas Keluarga Model:** Perbandingan sistematis antara *Random Split* dan *Group Split* (`eTLD+1`) pada 5 model (tabular, TF-IDF karakter, dan hibrida) masih jarang disajikan berdampingan dengan varians antar-*fold*.
3. **Evaluasi *Trade-off* Latensi *End-to-End*:** Benchmark sering melaporkan waktu inferensi model saja (*Model-Only*), padahal pada skenario *zero-fetch* biaya parsing dan ekstraksi fitur dari URL mentah sangat menentukan.

## 3. Posisi Kontribusi Studi Ini
* Menggabungkan **audit blok data**, **evaluasi anti-*leakage* `StratifiedGroupKFold` (`eTLD+1`)**, **perbandingan 5 model**, **analisis kesalahan ter-defang**, dan **pengukuran latensi *Model-Only* vs *End-to-End*** dalam satu alur yang dapat direproduksi.
