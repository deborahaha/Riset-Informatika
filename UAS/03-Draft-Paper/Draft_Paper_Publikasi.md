# Audit Integritas Data dan Evaluasi Anti-Domain Leakage (eTLD+1) pada Deteksi URL Phishing Berbasis Fitur Leksikal dan TF-IDF Karakter

**Deborah Christian Lewi**  
Program Studi Informatika, UPN "Veteran" Jawa Timur 
NPM: 23081010050 | Email: 23081010169

---

## Abstrak
Deteksi URL *phishing* tanpa membuka konten halaman web (*zero-fetch*) menawarkan kecepatan tinggi dan meminimalkan risiko paparan *malware* saat pemeriksaan tautan. Namun, evaluasi pembelajaran mesin pada dataset URL publik kerap terganggu oleh dua masalah metodologis: anomali label pada dataset *crowdsourced* dan *domain leakage* akibat pembagian data acak (*Random Split*). Penelitian ini melakukan audit integritas pada *Malicious URLs Dataset* (`malicious_phish.csv`, 651.191 baris mentah) dan membandingkan skema validasi silang 5-*fold* *StratifiedKFold* (*Random Split*) terhadap *StratifiedGroupKFold* berbasis *eTLD+1* (*Group Split*) pada lima konfigurasi model: *Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, dan model hibrida *SVM + TF-IDF Char*. Hasil audit mengidentifikasi 96.005 baris anomali (14,74%) pada segmen indeks akhir (`>= 555.186`), menghasilkan 422.734 URL bersih (379.400 *benign* / 89,75% dan 43.334 *phishing* / 10,25%). Pada evaluasi *Group Split*, seluruh model mengalami penurunan PR-AUC dibandingkan *Random Split* sebesar `0,022` hingga `0,073`, membuktikan adanya inflasi skor akibat *domain leakage*. Model hibrida **SVM + TF-IDF Char** meraih performa terbaik dengan rata-rata PR-AUC `0,879` (`0,8791`), F1 Tuned `0,778` (`0,7784`), dan *False Positive Rate* (FPR) `1,89%` *[lengkapi nilai ± SD dan ROC-AUC eksak dari hasil_eksperimen_summary.csv]*. Meski demikian, analisis latensi mengungkap *trade-off* signifikan: inferensi *Model-Only* SVM + TF-IDF Char hanya `0,25 ms / 1.000 URL`, sedangkan latensi *End-to-End* dari URL mentah mencapai `171,35 ms / 1.000 URL`—lebih lambat dibandingkan XGBoost (`64,01 ms / 1.000 URL`).

**Kata Kunci:** *phishing URL detection*, *domain leakage*, *eTLD+1*, *StratifiedGroupKFold*, *TF-IDF character n-gram*, *lexical features*.

---

## I. Pendahuluan
Serangan *phishing* tetap menjadi salah satu ancaman siber paling persisten karena memanfaatkan manipulasi tautan untuk menipu pengguna agar menyerahkan kredensial atau data sensitif. Pendekatan deteksi berbasis teks URL secara lokal (*zero-fetch*) semakin relevan untuk *browser extension*, *email gateway*, maupun perangkat terbatas karena tidak perlu melakukan *HTTP request* ke situs target yang berpotensi memuat *exploit* atau berubah tampilan setelah dilaporkan.

Meskipun banyak studi melaporkan kinerja tinggi pada dataset URL publik, validitas eksternal model sering kali terlalu optimistis akibat dua celah metodologis. Pertama, pembagian data secara acak menempatkan beberapa URL dari domain (*eTLD+1*) yang sama pada data latih sekaligus data uji (*domain leakage*), sehingga model menghafal nama domain alih-alih pola *phishing* yang dapat digeneralisasi ke domain baru. Kedua, kualitas label pada dataset gabungan publik jarang diaudit secara per segmen indeks sebelum pelatihan. Selain itu, pengukuran efisiensi kerap hanya melaporkan waktu prediksi matriks (*Model-Only*) tanpa menyertakan beban *parsing* dan ekstraksi fitur dari URL mentah (*End-to-End*).

Penelitian ini menjawab tiga pertanyaan: (1) bagaimana integritas label pada `malicious_phish.csv` secara kuantitatif, (2) seberapa besar dampak *domain leakage* pada lima model klasifikasi ketika dievaluasi dengan *Group Split eTLD+1*, dan (3) bagaimana *trade-off* antara akurasi deteksi serta latensi *Model-Only* vs *End-to-End*.

## II. Tinjauan Pustaka & Posisi Penelitian
*[Ringkas 4–6 artikel ilmiah terverifikasi dengan DOI aktif mengenai: (a) deteksi URL phishing berbasis fitur leksikal & tree/SVM, (b) representasi character n-gram / TF-IDF URL, dan (c) isu data leakage serta ketidaksesuaian distribusi pada benchmark keamanan siber. Pastikan setiap klaim angka atau kesimpulan literatur merujuk pada dokumen asli yang telah dibaca.]*

Dibandingkan pendekatan terdahulu yang cenderung langsung melatih model pada *random split*, penelitian ini menggabungkan audit segmen blok dataset, pembersihan dan kanonisasi URL tanpa koneksi jaringan, evaluasi 5-*fold* *StratifiedGroupKFold* berbasis `eTLD+1`, perbandingan lima model lintas paradigma fitur, serta pemisahan pengukuran latensi *Model-Only* dan *End-to-End*.

## III. Metodologi Penelitian
### A. Audit Data & Pembersihan
Penelitian menggunakan *Malicious URLs Dataset* (`malicious_phish.csv`, 651.191 baris, 4 kelas asli) [1] yang difokuskan pada tugas biner *benign* (`0`) vs *phishing* (`1`). Audit per blok indeks menemukan **96.005 baris anomali (`14,74%`)** pada indeks `>= 555.186` (Blok 4* dan Blok 5*), dengan indikasi kuat pertukaran label antara *benign* dan *phishing* serta keberadaan karakter rusak. Setelah pembuangan blok anomali, penyaringan kelas lain (*defacement*/*malware*), kanonisasi entitas HTML/skema/awalan `www.`, penghapusan karakter rusak, dan deduplikasi (total tersaring `132.452` baris selain blok anomali), diperoleh **422.734 URL bersih**: **379.400 *benign* (`89,75%`)** dan **43.334 *phishing* (`10,25%`)**, dengan rasio ketimpangan **`8,76 : 1`**.

![Audit Segmen Data](data_audit_segments.png)

### B. Ekstraksi 34 Fitur Leksikal & Pengelompokan eTLD+1
Sebanyak **34 fitur leksikal dan struktural** diekstraksi secara lokal tanpa *web fetching*, mencakup kelompok panjang & proporsi (`url_length`, `host_length`, `path_length`, `query_length`, `path_to_url_ratio`, `host_to_url_ratio`, `tld_length`), struktur *host*/*path* (`num_subdomains`, `num_path_segments`, `num_query_params`, `host_hyphens`, `host_digits`), kemunculan karakter & rasio, indikator risiko & entropi (`has_ip_address`, `has_non_std_port`, `has_double_slash_path`, `is_url_shortener`, `longest_token_len`, `has_long_hex_token`, `host_entropy`, `path_query_entropy`, `auth_kw_count`, `brand_in_sub_or_path`). Batas domain ditentukan secara luring menggunakan `tldextract` dengan parameter `include_psl_private_domains=False`, kemudian dikodekan sebagai *hashed group ID* berbasis `eTLD+1`.

### C. Desain Eksperimen, Model, & Threshold Tuning
Lima konfigurasi model dievaluasi: **Linear SVM**, **Random Forest**, **XGBoost** (pada 34 fitur tabular), **TF-IDF Char Only** (pada *n-gram* karakter), dan model hibrida **SVM + TF-IDF Char**. Setiap model diuji menggunakan validasi silang 5-*fold*:
1. **Group Split (`StratifiedGroupKFold`, `eTLD+1`):** Skenario utama anti-*domain leakage* (seluruh URL dari domain terdaftar yang sama ditempatkan pada satu *fold*).
2. **Random Split (`StratifiedKFold`):** Skenario kontrol untuk mengkuantifikasi inflasi skor akibat kebocoran domain.

Metrik utama adalah **PR-AUC** karena ketidakseimbangan kelas, didukung oleh **ROC-AUC**, **F1 Tuned**, **FPR/FNR**, dan *error analysis* menggunakan URL ter-*defang*. Penyetelan *threshold* F1 dilakukan secara internal pada validasi tiap *fold* tanpa menyentuh data uji; skala *margin* `decision_function` (SVM) dan probabilitas `predict_proba` (pohon) dicatat secara terpisah. Latensi diukur dalam milidetik per 1.000 URL untuk skenario **Model-Only** dan **End-to-End**.

## IV. Hasil dan Pembahasan
### A. Dampak *Domain Leakage* (Random Split vs Group Split)
Tabel I merangkum rata-rata metrik 5-*fold* untuk kelima model. Seluruh model mengalami penurunan performa ketika domain yang sama dipisahkan dari data latih dan data uji.

**Tabel I. Perbandingan PR-AUC dan F1 Tuned (5-Fold CV, Mean)**

| Model | Random PR-AUC | Group PR-AUC | Selisih PR-AUC | Random F1 Tuned | Group F1 Tuned | Selisih F1 | Group ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Linear SVM** | 0,618 | 0,596 | −0,022 (−3,6%) | 0,546 | 0,537 | −0,009 | [ISI] |
| **Random Forest** | 0,771 | 0,698 | −0,073 (−9,5%) | 0,664 | 0,614 | −0,050 | [ISI] |
| **XGBoost** | 0,807 | 0,739 | −0,068 (−8,4%) | 0,704 | 0,633 | −0,071 | [ISI] |
| **TF-IDF Char Only** | 0,923 | 0,850 | −0,073 (−7,9%) | 0,835 | 0,754 | −0,081 | [ISI] |
| **SVM + TF-IDF Char** | **0,932** | **0,879** | **−0,053 (−5,7%)** | **0,843** | **0,778** | **−0,065** | [ISI] |

*[Tambahkan kolom ± SD untuk tiap metrik serta nilai ROC-AUC, Precision, dan Recall persis dari `hasil_eksperimen_summary.csv`. Nilai tepat ringkasan SVM + TF-IDF Char pada Group Split: PR-AUC `0,8791`, F1 Tuned `0,7784`, FPR `1,89%`.]*

![Perbandingan Metrik Random vs Group Split](perbandingan_metrik.png)

Tiga temuan penting muncul dari grafik perbandingan di atas:
1. **Bukti konsisten *domain leakage*:** Seluruh model terinflasi di *Random Split* (`+0,022` hingga `+0,073` pada PR-AUC dan `+0,009` hingga `+0,081` pada F1 Tuned), dan *error bar* (Mean ± 1 SD) tampak jauh lebih lebar pada *Group Split*—mengindikasikan varians lintas domain baru yang sebelumnya tersamarkan.
2. **Keunggulan fitur karakter dan hibrida:** Penambahan *n-gram* karakter mengangkat PR-AUC *Group Split* secara tajam dibanding fitur tabular saja (**Linear SVM** `0,596` → **SVM + TF-IDF Char** `0,879`). Integrasi 34 fitur struktural di atas TF-IDF karakter menambah PR-AUC sebesar `+0,029` dibanding **TF-IDF Char Only** (`0,850`).
3. **Keseimbangan deteksi:** Pada model terbaik, kurva ROC, PR, serta matriks konfusi menunjukkan kemampuan pemisahan kelas yang kuat dengan tingkat salah alarm rendah (FPR `1,89%`).

![Kurva ROC](roc_curve.png)
![Kurva Precision-Recall](pr_curve.png)
![Confusion Matrix](confusion_matrix.png)
![Feature Importance](feature_importance.png)

### B. Trade-off Latensi: Model-Only vs End-to-End
**Tabel II. Latensi Inferensi Setara pada Group Split (ms / 1.000 URL, Mean)**

| Model | Model-Only (ms/1k) | End-to-End (ms/1k) | Rasio E2E / Model-Only |
| :--- | :---: | :---: | :---: |
| **Linear SVM** | 0,11 | 71,63 | 651,2× |
| **Random Forest** | 10,58 | 74,40 | 7,0× |
| **XGBoost** | 4,56 | **64,01** | 14,0× |
| **TF-IDF Char Only** | 0,19 | 108,37 | 570,4× |
| **SVM + TF-IDF Char** | 0,25 | 171,35 | 685,4× |

![Perbandingan Latensi Model-Only vs End-to-End](latensi_perbandingan.png)

Hasil *benchmark* membuktikan bahwa melaporkan waktu **Model-Only** saja dapat menyesatkan keputusan penerapan sistem nyata. Secara *Model-Only*, **SVM + TF-IDF Char** tampak luar biasa cepat (`0,25 ms / 1.000 URL`), tetapi beban ekstraksi 34 fitur leksikal sekaligus transformasi TF-IDF karakter mendorong latensi **End-to-End** menjadi `171,35 ms / 1.000 URL` (**685,4×** lebih lambat dari inferensi matriksnya dan `2,68×` lebih lambat dibanding **XGBoost** yang mencapai `64,01 ms / 1.000 URL`). Hal ini memunculkan pilihan arsitektur berjenjang: **XGBoost** cocok sebagai penyaring cepat tahap awal, sementara **SVM + TF-IDF Char** ideal untuk verifikasi presisi tinggi.

### C. Analisis Kesalahan (*Error Analysis*) & Keterbatasan
*[Isi dengan 3–5 contoh FP dan FN ter-defang paling ekstrem dari output notebook `eksperimen_phishing_url.ipynb`. Bahas pola dominan, seperti: (a) FN berupa bare domain tanpa path/query/kata kunci autentikasi yang menjadi batas alamiah fitur leksikal murni, dan (b) FP berupa URL resmi bank/layanan yang mengandung kata kunci sensitif.]*

Beberapa keterbatasan studi ini meliputi:
* Penggunaan `include_psl_private_domains=False` pada `tldextract` membuat platform *hosting* bersama (seperti subdomain berbeda pada *domain* penyedia layanan gratis) diperlakukan sebagai satu grup `eTLD+1`.
* Evaluasi masih terbatas pada satu dataset publik tanpa pengujian *cross-dataset* pada umpan URL *phishing* terbaru (*concept drift*).
* Kinerja *End-to-End* masih menggunakan implementasi Python murni tanpa kompilasi *regex* vektorisasi penuh atau optimalisasi *pipeline* produksi.

## V. Kesimpulan dan Saran
Audit integritas berhasil mengungkap dan memisahkan 96.005 baris anomali pada `malicious_phish.csv`, menghasilkan 422.734 URL bersih untuk evaluasi biner bebas *web fetching*. Skema validasi 5-*fold* *StratifiedGroupKFold* berbasis `eTLD+1` membuktikan adanya *domain leakage* yang menggelembungkan PR-AUC sebesar `0,022` hingga `0,073` pada evaluasi acak. Model **SVM + TF-IDF Char** meraih performa generalisasi terbaik (**PR-AUC `0,879`**, **F1 Tuned `0,778`**, **FPR `1,89%`**), sementara **XGBoost** unggul pada kecepatan **End-to-End** (`64,01 ms / 1.000 URL`).

Pengembangan lanjutan diarahkan pada: (1) uji sensitivitas `include_psl_private_domains=True`, (2) optimasi pra-pemrosesan dan ekstraksi fitur untuk memangkas *overhead* *End-to-End* model hibrida, serta (3) validasi lintas-dataset eksternal menggunakan umpan URL terkini.

## Daftar Pustaka
[1] M. Siddhartha, *Malicious URLs Dataset*, Kaggle, 2021. [Online]. Available: https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset
[2] L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001, doi: 10.1023/A:1010933404324.
[3] H. He and E. A. Garcia, "Learning from Imbalanced Data," *IEEE Transactions on Knowledge and Data Engineering*, vol. 21, no. 9, pp. 1263–1284, 2009, doi: 10.1109/TKDE.2008.239.
[4] S. Kapoor and A. Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science," *Patterns*, vol. 4, no. 9, Art. no. 100804, 2023, doi: 10.1016/j.patter.2023.100804.
[5] F. Rahmawati, F. A. Rafrastara, W. Ghozi, R. Rakhmat Sani, C. Umam, and A. Alomoush, "A Robust Phishing URL Detection Using Enhanced Lexical Features and Comparative Machine Learning Models," *Journal of Applied Informatics and Computing (JAIC)*, vol. 10, no. 5, pp. 4237–4249, Oct. 2026, doi: 10.30871/jaic.v10i5.14070.
[6] J. Alharbi, M. Bayousef, and H. Almisbahi, "URL-based phishing detection using XGBoost with engineered features," *Indonesian Journal of Electrical Engineering and Computer Science*, vol. 43, no. 3, pp. 908–927, Sept. 2026, doi: 10.11591/ijeecs.v43.i3.pp908-927.
[7] P. R. E. Gabriel, A. P. Sari, and A. Junaidi, "Phishing URL Detection Using TF-IDF Character N-Gram and Complement Naive Bayes," *bit-Tech*, vol. 9, no. 1, pp. 51–62, Aug. 2026, doi: 10.32877/bt.v9i1.3788.
[8] H. B. Krisanti and C. Umam, "Comparative Analysis of TinyBERT, SVM, and Char-CNN Models for Phishing URL Detection," *Sistemasi: Jurnal Sistem Informasi*, vol. 15, no. 5, pp. 1721–1730, 2026, doi: 10.32520/stmsi.v15i5.6345.
[9] J. D. Duarte *et al.*, "Machine Learning for Early Detection of Phishing URLs in Parked Domains: An Approach Applied to a Financial Institution," *IEEE Access*, vol. 13, 2025, doi: 10.1109/ACCESS.2025.3599454.
[10] T. Chen and C. Guestrin, "XGBoost: A Scalable Tree Boosting System," in *Proc. 22nd ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining*, 2016, pp. 785–794, doi: 10.1145/2939672.2939785.
[11] F. Pedregosa *et al.*, "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, no. 85, pp. 2825–2830, 2011. [Online]. Available: https://jmlr.org/papers/v12/pedregosa11a.html
[12] T. Saito and M. Rehmsmeier, "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets," *PLOS ONE*, vol. 10, no. 3, Art. no. e0118432, 2015, doi: 10.1371/journal.pone.0118432.
