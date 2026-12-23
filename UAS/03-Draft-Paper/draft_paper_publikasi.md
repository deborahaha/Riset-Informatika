# Audit Integritas Data dan Evaluasi Anti-Domain Leakage (eTLD+1) pada Deteksi URL Phishing Berbasis Fitur Leksikal dan TF-IDF Karakter

**Deborah Christian Lewi**  
Program Studi Informatika, UPN "Veteran" Jawa Timur  
NPM: 23081010050 | Email: `[lengkapi email aktif resmi]`

## Abstrak

Evaluasi deteksi URL *phishing* berbasis pembelajaran mesin pada dataset publik kerap rentan terhadap kebocoran domain (*domain leakage*) ketika URL dari domain terdaftar (*eTLD+1*) yang sama tersebar di data latih dan data uji. Penelitian ini melakukan audit integritas data secara menyeluruh terhadap *Malicious URLs Dataset* (`malicious_phish.csv`, 651.191 baris) tanpa mengakses konten web aktif (*zero-fetch*), serta membandingkan evaluasi *Random Split* (5-*fold* `StratifiedKFold`) terhadap evaluasi anti-kebocoran *Group Split* berbasis `eTLD+1` (5-*fold* `StratifiedGroupKFold`). Audit menemukan 96.005 baris anomali (14,74%) pada indeks `>= 555.186` dengan indikasi kuat label *benign* dan *phishing* tertukar serta karakter rusak. Setelah penyaringan kelas, pembersihan karakter rusak, kanonisasi URL, dan deduplikasi, diperoleh 422.734 URL bersih (379.400 *benign* / 89,75% vs 43.334 *phishing* / 10,25%; rasio ketimpangan 8,76:1). Lima konfigurasi model dievaluasi: *Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, dan model hibrida *SVM + TF-IDF Char*. Hasil eksperimen membuktikan bahwa *Random Split* menggelembungkan skor PR-AUC sebesar +0,0219 hingga +0,0732 (serta F1 *Tuned* sebesar +0,0089 hingga +0,0803) akibat rata-rata 77,82% baris uji berbagi `eTLD+1` dengan data latih, sekaligus menyamarkan varians antar-*fold* hingga 6,7×–18,6× lebih kecil. Pada evaluasi *Group Split* yang realistis, **SVM + TF-IDF Char** mencapai performa terbaik dengan **PR-AUC 0,8791 ± 0,0107**, **ROC-AUC 0,9775 ± 0,0032**, dan **F1 *Tuned* 0,7784 ± 0,0167** (dengan *FPR* 1,89% pada *Fold 1 Group Split*). Analisis latensi *End-to-End* ($n = 20.000$ URL mentah) mengungkap bahwa beban komputasi pada model linear/TF-IDF didominasi oleh prapemrosesan string (99,82%–99,85%), sehingga **XGBoost** menjadi opsi tercepat (64,01 ms/1.000 URL; ~15.623 URL/detik), sementara **SVM + TF-IDF Char** memerlukan 171,35 ms/1.000 URL (2,68× lebih lambat) namun meningkatkan PR-AUC +0,1401 dan F1 +0,1450 dibanding *XGBoost*.

**Kata Kunci:** deteksi URL *phishing*, audit integritas data, *domain leakage*, `eTLD+1`, fitur leksikal, TF-IDF *character n-gram*, PR-AUC.

## Abstract

*Machine-learning-based phishing URL detection evaluated on public datasets is prone to domain leakage when URLs sharing the same registered domain (eTLD+1) appear in both training and test splits. This study performs a comprehensive data integrity audit on the Malicious URLs Dataset (`malicious_phish.csv`, 651,191 rows) under a strict zero-fetch setting and compares a 5-fold random `StratifiedKFold` baseline against a leakage-free 5-fold `StratifiedGroupKFold` grouped by `eTLD+1`. The audit uncovers 96,005 anomalous rows (14.74%) starting at index 555,186 exhibiting strong evidence of swapped benign/phishing labels and corrupted encodings. After class filtering, malformed-character removal, URL canonicalization, and deduplication, 422,734 clean URLs remain (379,400 benign / 89.75% vs 43,334 phishing / 10.25%; 8.76:1 imbalance ratio). Five model configurations are benchmarked: Linear SVM, Random Forest, XGBoost, TF-IDF Char Only, and a hybrid SVM + TF-IDF Char model. Random splitting inflates PR-AUC by +0.0219 to +0.0732 (F1 Tuned by +0.0089 to +0.0803) because an average of 77.82% of test rows share an `eTLD+1` with training data, while masking cross-fold PR-AUC standard deviation by 6.7×–18.6×. Under the leak-free Group Split, **SVM + TF-IDF Char** achieves the best overall performance (**PR-AUC 0.8791 ± 0.0107**, **ROC-AUC 0.9775 ± 0.0032**, **F1 Tuned 0.7784 ± 0.0167**; Fold 1 FPR 1.89%). End-to-end latency profiling ($n = 20,000$ raw URLs) shows that preprocessing consumes 99.82%–99.85% of runtime for linear/TF-IDF models: **XGBoost** delivers the lowest end-to-end latency (64.01 ms/1,000 URLs; ~15,623 URLs/s), whereas **SVM + TF-IDF Char** requires 171.35 ms/1,000 URLs (2.68× slower) while improving PR-AUC by +0.1401 and F1 by +0.1450 over XGBoost.*

***Keywords:*** *phishing URL detection, data integrity audit, domain leakage, `eTLD+1`, lexical features, character n-gram TF-IDF, PR-AUC.*

---

## I. Pendahuluan

Serangan *phishing* tetap menjadi salah satu vektor intrusi awal yang paling banyak dimanfaatkan untuk pencurian kredensial, pengambilalihan akun, dan penipuan finansial. Pada lingkungan operasional seperti *proxy* jaringan, gerbang email, maupun ekstensi peramban, sistem deteksi awal dituntut mampu menyaring URL berbahaya secara lokal tanpa mengunduh atau merender konten halaman tujuan (*zero-fetch*) guna mencegah paparan skrip berbahaya, menjaga privasi pengguna, serta meminimalkan latensi. Oleh karena itu, deteksi berbasis string URL—melalui fitur leksikal-struktural dan representasi *character n-gram*—menjadi pendekatan praktis dan ringan.

Meski demikian, tingginya angka akurasi yang dilaporkan pada banyak studi deteksi URL *phishing* kerap tidak mencerminkan kemampuan generalisasi sebenarnya terhadap domain baru (*zero-day*). Kapoor dan Narayanan [1] menegaskan bahwa kebocoran data (*data leakage*) merupakan salah satu pemicu utama krisis reproduksibilitas dalam penelitian berbasis pembelajaran mesin. Pada konteks URL, pembagian data acak (*random split*) memungkinkan URL yang berasal dari domain terdaftar (*effective top-level domain plus one*, `eTLD+1`) yang sama muncul di data latih sekaligus data uji, sehingga model cenderung menghafal identitas domain alih-alih mempelajari pola serangan. Selain itu, dataset publik populer seperti *Malicious URLs Dataset* (`malicious_phish.csv`) [2] jarang diaudit per blok indeks untuk mendeteksi artefak pengumpulan data, karakter rusak, maupun anomali pelabelan sebelum pelatihan model.

Penelitian ini bertujuan menjawab tiga pertanyaan utama:
1. Apakah terdapat anomali struktural atau pelabelan pada `malicious_phish.csv` yang dapat membiaskan pembelajaran model jika digunakan langsung tanpa audit?
2. Seberapa besar inflasi metrik evaluasi dan penyembunyian varians antar-*fold* yang ditimbulkan oleh kebocoran domain (*random split*) dibandingkan evaluasi anti-kebocoran berbasis `eTLD+1` (*group split*)?
3. Bagaimana *trade-off* antara kualitas deteksi (PR-AUC, ROC-AUC, F1 *Tuned*), kontribusi ablasi fitur leksikal vs TF-IDF karakter, serta latensi inferensi *Model-Only* dan *End-to-End* pada lima konfigurasi model?

Kontribusi utama penelitian ini meliputi: (1) audit kuantitatif segmentasi indeks `malicious_phish.csv` yang mengungkap 96.005 baris anomali pada indeks `>= 555.186`; (2) protokol evaluasi 5-*fold* *anti-leakage* berbasis `eTLD+1` dengan *threshold tuning* internal bebas sentuhan data uji; (3) uji ablasi lima model yang memisahkan kontribusi fitur leksikal murni, *TF-IDF character n-gram* murni, dan kombinasi hibrida; serta (4) pengukuran latensi *End-to-End* setara (*apple-to-apple*) dari string URL mentah disertai *error analysis* berbasis URL yang telah di-*defang*.

---

## II. Tinjauan Pustaka dan *Research Gap*

Pemanfaatan fitur leksikal dan algoritma *ensemble* pada deteksi URL *phishing* telah banyak dieksplorasi pada literatur terkini. Rahmawati *et al.* [3] mengevaluasi dataset *Malicious URLs* [2] menggunakan *enhanced lexical features* dengan skema *stratified 5-fold cross-validation* serta pelaporan PR-AUC, dan memperoleh akurasi 95,47% (*Random Forest*), 97,86% (*XGBoost*), serta 98,59% (*CNN-LSTM*). Alharbi, Bayousef, dan Almisbahi [4] merancang 40 fitur rekayasa URL untuk *XGBoost* pada gabungan data Kaggle dan Mendeley (56.369 *phishing*, 39.367 *legitimate*), mencapai akurasi 98% dengan waktu komputasi sangat cepat ($1{,}6977 \times 10^{-6}$ detik/URL) dan waktu respons *online* 0,026225 detik/URL. Pada konteks deteksi dini domain terparkir (*parked domains*) di institusi keuangan, Duarte *et al.* [5] memadukan fitur berbasis pemantauan SSL dengan *LightGBM* pada 211.659 URL seimbang (*10-fold CV*) dan meraih *recall* 96,02% serta akurasi 97,28%.

Pendekatan berbasis representasi karakter (*character n-gram*) turut terbukti tangguh terhadap variasi penulisan URL tanpa bergantung pada kamus kata. Gabriel, Sari, dan Junaidi [6] mengombinasikan *TF-IDF character n-gram* dengan *Complement Naive Bayes* pada dataset gabungan Kaggle dan GitHub yang melalui tahap validasi, normalisasi, dan deduplikasi. Krisanti dan Umam [7] membandingkan *TinyBERT* (akurasi 0,9925; *recall* 0,9512; F1 0,9387) terhadap *SVM char n-gram*, *Random Forest* leksikal, dan *Char-CNN* pada 49.750 URL terbinarisasi menggunakan pembagian *stratified* 70–15–15% beserta kurva ROC dan PR.

Di sisi metodologi evaluasi, He dan Garcia [8] menekankan keterbatasan metrik *Accuracy* pada distribusi kelas yang tidak seimbang, sedangkan Saito dan Rehmsmeier [9] membuktikan secara teoretis dan empiris bahwa kurva *Precision–Recall* (PR-AUC) jauh lebih informatif dibanding kurva ROC ketika proporsi kelas minoritas kecil. Selaras dengan kerangka reproduksibilitas Kapoor dan Narayanan [1], *research gap* yang diisi oleh penelitian ini terangkum dalam tiga celah utama: (1) literatur yang menggunakan *Malicious URLs Dataset* [2], [3] umumnya tidak mendokumentasikan audit blok indeks terkait anomali pelabelan pada segmen akhir dataset; (2) mayoritas studi [3], [5], [6], [7] masih mengandalkan *stratified random split* alih-alih pengelompokan ketat `eTLD+1` (*zero domain overlap*), serta sebagian menggunakan dataset seimbang atau subset kecil [5], [7]; dan (3) perbandingan latensi jarang memisahkan antara waktu inferensi *Model-Only* dan *End-to-End* dari string URL mentah pada uji ablasi *TF-IDF Char Only* vs hibrida *SVM + TF-IDF Char* [4], [6], [7].

---

## III. Metodologi Penelitian

### A. Audit Data dan Pembersihan Dataset

Dataset sumber adalah *Malicious URLs Dataset* (`malicious_phish.csv`) [2] yang terdiri atas 651.191 baris dan dua kolom (`url`, `type`) dengan distribusi mentah: *benign* 428.103 (65,74%), *defacement* 96.457 (14,81%), *phishing* 94.111 (14,45%), dan *malware* 32.520 (4,99%). Fokus penelitian ini adalah klasifikasi biner *phishing* (`1`) melawan *benign* (`0`) dalam mode *zero-fetch*.

Sebelum pemodelan, dilakukan audit integritas per blok indeks berdasarkan pola perubahan distribusi kelas pada urutan file asli:

* **Blok 1 (indeks 0–520.325):** 520.326 baris (380.195 *benign*, 96.457 *defacement*, 12.553 *malware*, 31.121 *phishing*).
* **Blok 2 (indeks 520.326–535.218):** 14.893 baris (4 *benign*, 14.889 *phishing*).
* **Blok 3 (indeks 535.219–555.185):** 19.967 baris (seluruhnya *malware*).
* **Blok 4\* (indeks 555.186–603.181):** 47.996 baris (47.904 *benign*, 92 *phishing*).
* **Blok 5\* (indeks 603.182–651.190):** 48.009 baris (seluruhnya *phishing*).

Hasil diagnostik pada **Blok 4\*** dan **Blok 5\*** mengindikasikan anomali pengumpulan data dan indikasi kuat label tertukar (*label swap*): 4.366 dari 47.904 URL berlabel *benign* di Blok 4\* (9,11%) cocok persis dengan URL berlabel *phishing* pada Blok 1–2 (0 cocok dengan *benign*), sementara pada Blok 5\* terdapat 34 URL berlabel *phishing* yang cocok persis dengan URL *benign* pada Blok 1–2 (0 cocok dengan *phishing*). Artefak sintaksis antar-segmen juga menyimpang drastis pada blok valid (pengali kemunculan `https://` 29,7×; `http://` 4,4×; `www.` 343,5×; dan entitas HTML `&amp;` 264,0×). Visualisasi distribusi segmen disajikan pada **Gambar 1 (`data_audit_segments.png`)**.

![Distribusi segmen indeks dan temuan anomali label pada malicious_phish.csv](data_audit_segments.png)  
*Gambar 1. Audit segmentasi indeks dataset `malicious_phish.csv` yang memperlihatkan Blok 4\* dan Blok 5\* (`>= 555.186`) sebagai segmen anomali.*

Tahapan pembersihan berurutan dijalankan sebagai berikut:
1. Membuang seluruh **Blok 4\* dan Blok 5\***: **−96.005 baris** (14,74% data mentah, mencakup 48.101 URL berlabel *phishing* atau 51,11% total *phishing* mentah).
2. Menyaring kelas di luar fokus penelitian (*defacement* 96.457 + *malware* 32.520): **−128.977 baris**, menyisakan **426.209** baris valid (*benign* dan *phishing*).
3. Menghapus baris dengan karakter kontrol/spasi/non-ASCII sebelum *decode* HTML (**−335 baris**) dan pasca-*multi-pass* `html.unescape` hingga 3 iterasi (**−121 baris**).
4. Menghapus duplikat kanonis (**−3.019 baris**), dengan konflik label tersisa sebesar 0.

Total baris tersaring di luar Blok 4\*–5\* adalah **132.452 baris** (128.977 + 335 + 121 + 3.019), menghasilkan dataset bersih akhir sebanyak **422.734 URL**: **379.400 *benign* (89,75%)** dan **43.334 *phishing* (10,25%)** dengan rasio ketimpangan **8,76:1**. Dataset bersih ini mencakup **142.120 *host* unik** (108.940 *benign*, 33.206 *phishing*, 26 tumpang tindih lintas kelas) dan **114.045 `reg_domain` (`eTLD+1`) unik** (86.484 *benign*, 27.675 *phishing*, 114 tumpang tindih lintas kelas).

### B. Kanonisasi URL dan Ekstraksi 34 Fitur Leksikal Murni

Setiap URL melalui *multi-pass* `html.unescape` (hingga 3×), konversi huruf kecil, penghapusan skema protokol (`http://`, `https://`, dan skema lain), penghapusan prefiks `www.` berulang (dengan penjaga keamanan `www.com` agar tidak terpotong), serta penghapusan tanda `/` di ujung kanan. Untuk menjaga reproduksibilitas dan mencegah kebocoran artefak `http`/`https`/`www.` antar-segmen, seluruh **34 fitur leksikal-struktural** diekstraksi murni dari string kanonis secara lokal tanpa koneksi jaringan (0 NaN, 0 Inf), dikelompokkan dalam **Tabel A**.

**Tabel A.** Daftar Lengkap 34 Fitur Leksikal-Struktural (`FEAT_COLS`)

| Kelompok Fitur | Jumlah | Nama Fitur Eksak |
| :--- | :---: | :--- |
| Panjang & Proporsi | 6 | `url_length`\*, `host_length`\*, `path_length`\*, `query_length`\*, `path_to_url_ratio`, `host_to_url_ratio` |
| Struktur *Host*, *Path*, & *Query* | 6 | `num_subdomains`\*, `tld_length`, `num_path_segments`\*, `num_query_params`\*, `host_hyphens`\*, `host_digits`\* |
| Kemunculan Karakter & Rasio | 12 | `count_dots`\*, `count_hyphens`\*, `count_underscores`\*, `count_slashes`\*, `count_question`\*, `count_equal`\*, `count_ampersand`\*, `count_at`\*, `count_percent`\*, `count_digits`\*, `digit_ratio`, `special_char_ratio` |
| Indikator Risiko, Entropi, & Kata Kunci | 10 | `has_ip_address`, `has_non_std_port`, `has_double_slash_path`, `is_url_shortener`, `longest_token_len`\*, `has_long_hex_token`, `host_entropy`, `path_query_entropy`, `auth_kw_count`\*, `brand_in_sub_or_path` |

*Catatan: Tanda bintang (`*`) menandakan **21 fitur `LOG_COLS`** yang ditransformasi menggunakan `log1p(max(x, 0))` sebelum `RobustScaler` khusus untuk model berbasis SVM. Pencocokan kata kunci autentikasi (`auth_kw_count`, 28 pola seperti `login`, `signin`, `verify`, `secure`, `account`, `password`, `webscr`, `billing`, `token`, `invoice`) dan nama merek di *subdomain*/*path* (`brand_in_sub_or_path`, 26 merek seperti `paypal`, `apple`, `microsoft`, `netflix`, `amazon`, `google`, `dhl`, `fedex`) menggunakan batas kata `(?<![a-z])...(?![a-z])` untuk menekan *false match* seperti `author_freedom` atau `pineapple`. Daftar pemendek URL (`is_url_shortener`) mencakup 19 domain (mis. `bit.ly`, `tinyurl.com`, `t.co`, `s.id`).*

Untuk keperluan unggahan aman repositori GitHub, dataset fitur yang diarsipkan (`phishing_features_cleaned.csv.gz`, 9,24 MB) hanya memuat 34 fitur numerik dan label biner tanpa menyimpan string URL *phishing* aktif.

### C. Skema Evaluasi Anti-*Domain Leakage*, Arsitektur Model, dan Hiperparameter

Untuk mengukur secara tepat dampak kebocoran domain [1], setiap model dievaluasi dalam dua skenario 5-*fold cross-validation* menggunakan pustaka Scikit-learn [12], XGBoost [11], dan Random Forest [10]:
* **Group Split (Utama — Anti-*Domain Leakage*):** `StratifiedGroupKFold(n_splits=5)` dikelompokkan berdasarkan `reg_domain` (`eTLD+1`) hasil `tldextract` dengan `suffix_list_urls=()` (offline, *default* `include_psl_private_domains=False`). Di seluruh lima *fold*, tumpang tindih `eTLD+1` antara data latih (*dev*) dan data uji (*test*) terverifikasi **0**.
* **Random Split (Pembanding — Rentan *Domain Leakage*):** `StratifiedKFold(n_splits=5)` acak berstrata. Rata-rata di lima *fold*, **13.164 `reg_domain`** tumpang tindih antara data latih dan uji sehingga **77,82% baris uji** berbagi `eTLD+1` dengan data latih.

Seluruh transformasi (`log1p`, `RobustScaler`, `TfidfVectorizer`) di-*fit* secara eksklusif pada data latih masing-masing *fold*. Pencarian ambang batas keputusan (*threshold tuning*) pemaksimal F1 dilakukan **secara internal** di dalam *dev* melalui *inner split* (selaras kelompok `eTLD+1` pada *Group Split*) tanpa pernah menyentuh data uji, lalu dibekukan saat memprediksi *test set*.

Lima konfigurasi model yang dibandingkan beserta hiperparameter intinya:
1. **Linear SVM:** `log1p` (21 `LOG_COLS`) + `RobustScaler` + `LinearSVC(class_weight="balanced", dual="auto", max_iter=3000)`.
2. **Random Forest [10]:** 34 fitur mentah + `RandomForestClassifier(n_estimators=120, max_depth=16, min_samples_leaf=3, class_weight="balanced_subsample", n_jobs=-1)`.
3. **XGBoost [11]:** 34 fitur mentah + `XGBClassifier(n_estimators=250, max_depth=6, learning_rate=0.08, subsample=0.8, colsample_bytree=0.8, scale_pos_weight=neg/pos, tree_method="hist", n_jobs=-1)`.
4. **TF-IDF Char Only:** `TfidfVectorizer(analyzer="char_wb", ngram_range=(3, 5), max_features=30000, sublinear_tf=True, min_df=5)` pada string URL kanonis + `LinearSVC(class_weight="balanced", dual="auto", max_iter=3000)`.
5. **SVM + TF-IDF Char (Hibrida):** Penggabungan matriks *sparse* dari `RobustScaler` (34 fitur leksikal pasca-`log1p`) dan `TfidfVectorizer` (30.000 fitur *char n-gram*) + `LinearSVC(class_weight="balanced", dual="auto", max_iter=3000)`.

Seluruh eksperimen (total 10 *fold* pelatihan dan evaluasi: *Group Split* 3.797,3 detik / 63,3 menit; *Random Split* 3.785,7 detik / 63,1 menit; total **7.583,0 detik / 126,4 menit**) berjalan pada CPU di Google Colab. Mengingat ketimpangan kelas 8,76:1 [8], metrik utama yang diprioritaskan adalah **PR-AUC** (*average precision*) [9], didampingi **ROC-AUC**, **F1 *Tuned***, **F1 *Default***, *Precision*, *Recall*, *FPR*, dan *FNR*.

---

## IV. Hasil dan Pembahasan

### A. Perbandingan Performa 5-*Fold*: *Group Split* (`eTLD+1`) vs *Random Split*

**Tabel I** merangkum rata-rata ± 1 simpangan baku (SD) lintas 5 *fold* untuk kelima model pada kedua skema pembagian data, beserta besaran penurunan akibat penutupan *domain leakage* ($\Delta = \text{Group} - \text{Random}$).

**Tabel I.** Performa 5-*Fold Cross-Validation*: *Group Split* (`eTLD+1`) vs *Random Split* (Kelas Positif: *Phishing* = 1)

| Model | PR-AUC Group | PR-AUC Random | $\Delta$ PR-AUC | ROC-AUC Group | ROC-AUC Random | $\Delta$ ROC-AUC | F1 *Tuned* Group (*Default*) | F1 *Tuned* Random (*Default*) | $\Delta$ F1 *Tuned* | Prec / Rec (Group) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM | 0,5963 ± 0,0764 | 0,6182 ± 0,0041 | −0,0219 | 0,9008 ± 0,0206 | 0,9095 ± 0,0007 | −0,0087 | 0,5374 ± 0,0352 (0,5080) | 0,5463 ± 0,0033 (0,5123) | −0,0089 | 0,4355 / 0,7164 |
| Random Forest | 0,6978 ± 0,0114 | 0,7710 ± 0,0017 | −0,0732 | 0,9322 ± 0,0165 | 0,9561 ± 0,0003 | −0,0239 | 0,6138 ± 0,0064 (0,5592) | 0,6644 ± 0,0015 (0,6068) | −0,0506 | 0,6316 / 0,6018 |
| XGBoost | 0,7390 ± 0,0251 | 0,8075 ± 0,0026 | −0,0685 | 0,9400 ± 0,0145 | 0,9622 ± 0,0002 | −0,0222 | 0,6334 ± 0,0346 (0,5553) | 0,7041 ± 0,0044 (0,6062) | −0,0707 | 0,7025 / 0,5991 |
| TF-IDF Char Only | 0,8503 ± 0,0151 | 0,9226 ± 0,0016 | −0,0723 | 0,9689 ± 0,0075 | 0,9876 ± 0,0004 | −0,0187 | 0,7544 ± 0,0171 (0,6896) | 0,8347 ± 0,0022 (0,7987) | −0,0803 | 0,7910 / 0,7255 |
| **SVM + TF-IDF Char** | **0,8791 ± 0,0107** | **0,9318 ± 0,0015** | **−0,0527** | **0,9775 ± 0,0032** | **0,9891 ± 0,0004** | **−0,0116** | **0,7784 ± 0,0167 (0,7281)** | **0,8431 ± 0,0023 (0,8060)** | **−0,0647** | **0,7829 / 0,7790** |

*Catatan: Nilai F1 Tuned rata-rata 5-fold tidak identik persis dengan $2 \times P_{\text{mean}} \times R_{\text{mean}} / (P_{\text{mean}} + R_{\text{mean}})$ karena rata-rata harmonik dihitung per fold sebelum dirata-ratakan.*

![Perbandingan PR-AUC dan F1 Tuned antara Random Split dan Group Split](perbandingan_metrik.png)  
*Gambar 2. Bukti visual inflasi skor akibat domain leakage (`Random Split` vs `Group Split eTLD+1`, mean ± 1 SD).*

Tiga temuan utama mengemuka dari **Tabel I** dan **Gambar 2**:

1. **Bukti Kuantitatif *Domain Leakage* dan Varians Tersembunyi:** Ketika tumpang tindih `eTLD+1` (77,82% baris uji) ditutup, PR-AUC turun pada seluruh model sebesar **−0,0219 hingga −0,0732** (−3,5% hingga −9,5%), ROC-AUC turun **−0,0087 hingga −0,0239**, dan F1 *Tuned* turun **−0,0089 hingga −0,0803** (−1,6% hingga −10,0%). Efek yang lebih mencolok terlihat pada kestabilan: simpangan baku (SD) PR-AUC pada *Group Split* melonjak **6,7× hingga 18,6×** lebih besar dibanding *Random Split* (mis. *Linear SVM* dari ±0,0041 menjadi ±0,0764, dengan rata-rata tanpa *Fold 4* sebesar 0,6278; *Random Forest* dari ±0,0017 menjadi ±0,0114; *XGBoost* dari ±0,0026 menjadi ±0,0251). Evaluasi *Random Split* terbukti menciptakan ilusi performa tinggi sekaligus stabilitas semu.
2. **Ketidakseimbangan Ukuran dan *Base Rate* pada *Group Split*:** Meskipun `overlap_eTLD+1 = 0` terjaga di seluruh lima *fold*, ukuran uji tidak seragam (*Fold 1*: 76.852 / 18,18%; *Fold 2*: 69.143 / 16,36%; *Fold 3*: 76.936 / 18,20%; *Fold 4*: 73.025 / 17,27%; **Fold 5: 126.778 / 29,99%**, atau 1,83× ukuran *Fold 2*). Prevalensi *phishing* pada *Fold 5* anjlok ke **6,75%** (turun 48,1% dibanding *Fold 1* sebesar 13,01%; *Fold 2–4* berada pada 10,49%–12,04%). Penyebab utamanya adalah domain *benign* bervolume besar (`wikipedia.org` 12.876 URL, `youtube.com` 8.626 URL, `facebook.com` 8.304 URL) serta penggabungan *platform hosting* multi-pengguna (`blogspot.com` 7.450 URL, `000webhostapp.com`, `pastehtml.com`, `google.com`, `sharepoint.com`) ke dalam satu `reg_domain` akibat konfigurasi *default* `include_psl_private_domains=False`. Pergeseran *base rate* antar-*fold* ini secara langsung memperbesar fluktuasi PR-AUC.
3. **Uji Ablasi dan Dampak *Threshold Tuning* Internal:** Representasi karakter mendominasi performa: *TF-IDF Char Only* saja sudah melampaui *XGBoost* leksikal sebesar **+0,1113 PR-AUC** dan **+0,1210 F1**. Menggabungkan 34 fitur leksikal ke dalam **SVM + TF-IDF Char** memberikan peningkatan tambahan konsisten terhadap *TF-IDF Char Only* (**+0,0288 PR-AUC**, **+0,0086 ROC-AUC**, **+0,0240 F1**), serta mengungguli *XGBoost* sebesar **+0,1401 PR-AUC** dan **+0,1450 F1** (dan *Linear SVM* sebesar **+0,2828 PR-AUC** dan **+0,2410 F1**). Selain itu, *threshold tuning* internal mendongkrak F1 di seluruh model (*Group Split*: **+0,0294 hingga +0,0781**). Menariknya, pada ambang *default* (`0,5`), F1 rata-rata *XGBoost* (0,5553) sedikit tertinggal di bawah *Random Forest* (0,5592) akibat pergeseran probabilitas oleh `scale_pos_weight`; setelah *tuning* internal (+0,0781), *XGBoost* menyalip ke 0,6334.

![Kurva ROC lima model pada Group Split Fold 1](roc_curve.png)  
*Gambar 3. Kurva ROC lima model pada `Group Split` Fold 1.*

![Kurva Precision-Recall lima model pada Group Split Fold 1](pr_curve.png)  
*Gambar 4. Kurva Precision–Recall lima model pada `Group Split` Fold 1 yang memperlihatkan pemisahan performa jauh lebih lebar dibanding ROC.*

### B. Rincian *Confusion Matrix* (*Fold 1 Group Split*)

Untuk melihat profil kesalahan secara operasional, **Tabel II** menyajikan hasil pada **Fold 1 *Group Split*** ($N = 76.852$ URL uji; 66.851 *benign*, 10.001 *phishing* / 13,01%). Sebagai acuan *baseline* naif, model yang selalu memprediksi *benign* akan menghasilkan akurasi **86,99%**.

**Tabel II.** *Confusion Matrix* dan Metrik Klasifikasi pada *Fold 1 Group Split* ($N = 76.852$)

| Model (*Threshold* Fold 1) | TN / FP | FN / TP | Accuracy | Precision | Recall | F1 | FPR | FNR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM (*margin* ≥ 0,523) | 60.810 / 6.041 | 3.579 / 6.422 | 87,48% | 0,5153 | 0,6421 | 0,5718 | 9,04% | 35,79% |
| Random Forest (*prob* ≥ 0,784) | 64.510 / 2.341 | 4.632 / 5.369 | 90,93% | 0,6964 | 0,5368 | 0,6063 | 3,50% | 46,32% |
| XGBoost (*prob* ≥ 0,849) | 65.069 / 1.782 | 4.427 / 5.574 | 91,92% | 0,7577 | 0,5573 | 0,6423 | 2,67% | 44,27% |
| TF-IDF Char Only (*margin* ≥ 0,736) | 65.570 / 1.281 | 3.319 / 6.682 | 94,01% | 0,8391 | 0,6681 | 0,7439 | 1,92% | 33,19% |
| **SVM + TF-IDF Char (*margin* ≥ 0,6574)** | **65.585 / 1.266** | **2.949 / 7.052** | **94,52%** | **0,8478** | **0,7051** | **0,7699** | **1,89%** | **29,49%** |

*Catatan: Ambang batas pada varian `LinearSVC` merupakan jarak margin `decision_function`, bukan probabilitas pada rentang `[0, 1]`.*

![Confusion Matrix lima model pada Group Split Fold 1](confusion_matrix.png)  
*Gambar 5. Confusion Matrix lima model pada `Group Split` Fold 1 menggunakan ambang batas validasi internal.*

Akurasi *Linear SVM* (87,48%) hanya unggul +0,49 poin persentase di atas *baseline* naif (86,99%) karena tingginya *false alarm* (6.041 FP; FPR 9,04%), menegaskan kembali argumen He dan Garcia [8] serta Saito dan Rehmsmeier [9] bahwa *Accuracy* tidak memadai pada data timpang. Pada **Fold 1**, **SVM + TF-IDF Char** meraih kinerja terbaik di seluruh metrik: memangkas total kesalahan (FP + FN) menjadi **4.215 URL (5,48%)** dibanding 6.209 URL (8,08%) pada *XGBoost*, menurunkan *False Positive* sebesar **−29,0%** dibanding *XGBoost* (1.782 → 1.266), **−45,9%** dibanding *Random Forest*, **−79,0%** dibanding *Linear SVM*, dan **−1,2%** dibanding *TF-IDF Char Only*, sembari menurunkan *False Negative* sebesar **−33,4%** dibanding *XGBoost* (4.427 → 2.949) dan **−11,1%** dibanding *TF-IDF Char Only* (3.319 → 2.949).

### C. Evaluasi Latensi: *Model-Only* vs *End-to-End*

Agar adil (*apple-to-apple*), **Tabel III** membandingkan waktu inferensi *Model-Only* (matriks fitur siap pakai) terhadap waktu *End-to-End* (dari string URL mentah hingga keluaran prediksi pada sampel $n = 20.000$ URL) untuk *Group Split*.

**Tabel III.** Rata-Rata Latensi Inferensi per 1.000 URL (*Group Split*)

| Model | *Model-Only* (ms/1k URL) | *End-to-End* (ms/1k URL) | Rasio E2E / Model | Proporsi Non-Model | Estimasi *Throughput* E2E (URL/detik) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Linear SVM | 0,11 | 71,63 | 651,2× | 99,85% | ~13.961 |
| Random Forest | 10,58 | 74,40 | 7,0× | 85,78% | ~13.441 |
| **XGBoost** | 4,56 | **64,01** | 14,0× | 92,88% | **~15.623** |
| TF-IDF Char Only | 0,19 | 108,37 | 570,4× | 99,82% | ~9.228 |
| SVM + TF-IDF Char | 0,25 | 171,35 | 685,4× | 99,85% | ~5.836 |

![Perbandingan latensi Model-Only dan End-to-End pada Group Split](latensi_perbandingan.png)  
*Gambar 6. Perbandingan rata-rata latensi inferensi Model-Only vs End-to-End (ms per 1.000 URL, `Group Split`).*

Hampir seluruh beban waktu pada model linear dan TF-IDF (99,82%–99,85%) berasal dari kanonisasi string, *parsing* `eTLD+1`, ekstraksi 34 fitur, dan transformasi TF-IDF, bukan operasi aljabar linear pengklasifikasi. Menambahkan 34 fitur leksikal ke *TF-IDF Char Only* menambah latensi *End-to-End* sebesar **+62,98 ms/1k (+58,1%)**, menjadikan **SVM + TF-IDF Char** **2,68× lebih lambat** dibanding *XGBoost* (+107,34 ms/1k).

Pengukuran tunggal (*single-run*) tanpa *warm-up* juga menimbulkan *jitter* (*cold cache* PSL/CPU), yang tampak jelas pada rentang *End-to-End* di *Random Split*: *Linear SVM* 55,73–57,69 ms/1k, *Random Forest* 62,64–107,37 ms/1k, *XGBoost* 56,62–95,20 ms/1k, *TF-IDF Char Only* 96,12–170,78 ms/1k, dan *SVM + TF-IDF Char* 151,25–246,59 ms/1k. Variabilitas inilah yang menjelaskan mengapa rata-rata *End-to-End* *XGBoost* (64,01 ms) tampak sedikit lebih cepat daripada *Linear SVM* (71,63 ms) pada *Group Split*. Dalam skenario penerapan nyata, arsitektur bertingkat (*cascade*) merupakan kompromi paling efisien: **XGBoost** sebagai penyaring awal ber-*throughput* tinggi (~15.623 URL/detik), diteruskan ke **SVM + TF-IDF Char** sebagai pengklasifikasi utama berpresisi tinggi (~5.836 URL/detik) pada lalu lintas yang meragukan.

### D. Analisis Kesalahan (*Error Analysis*) dan Interpretabilitas

Pada log *EDA* dataset bersih awal ($n = 422.864$, selisih 130 baris / 0,03% sebelum filter karakter pasca-*unescape* bertingkat), terlihat perbedaan struktural mencolok antar-kelas: URL *phishing* didominasi bagian *host* (`host_to_url_ratio` rata-rata 0,695 vs 0,398 pada *benign*, 1,75× lebih besar), sementara URL *benign* memiliki *path* lebih panjang dan kompleks (`path_to_url_ratio` 0,538 vs 0,235; `path_query_entropy` 3,456 vs 1,851; `count_hyphens` 1,937 vs 0,672). Sebaliknya, indikator anomali pada *host* jauh lebih tinggi pada *phishing*, seperti `host_digits` (9,11×), `host_hyphens` (6,25×), `count_at` (14,0×), dan `has_double_slash_path` (20,0×). Peringkat 15 fitur paling berpengaruh bagi *XGBoost* dan *Random Forest* pada *Group Split Fold 1* divisualisasikan pada **Gambar 7 (`feature_importance.png`)**—perlu diperhatikan bahwa nilai *default* `feature_importances_` pada *XGBoost* (*gain*) berbeda skala dan definisi dengan *Random Forest* (*mean decrease in impurity*/MDI yang cenderung bias ke fitur kontinu berkardinalitas tinggi), sehingga besarannya tidak dibandingkan lintas-panel secara mentah.

![Top 15 Feature Importance pada XGBoost dan Random Forest Group Split Fold 1](feature_importance.png)  
*Gambar 7. Lima belas fitur leksikal terpenting menurut XGBoost (gain) dan Random Forest (MDI/Gini) pada `Group Split` Fold 1.*

Analisis kesalahan terhadap **SVM + TF-IDF Char** pada *Fold 1 Group Split* (1.266 FP dan 2.949 FN; seluruh URL telah di-*defang*) memperlihatkan batas alamiah pendekatan *zero-fetch*:
* **False Negative (*phishing* lolos menjadi *benign*):** Sebanyak **1.269 dari 2.949 FN (43,0%)** berupa **domain telanjang (*bare domain*)** tanpa *path* maupun *query* (sisanya 1.680 / 57,0% memuat *path*/*query* ringan atau menyerupai situs reguler, seperti contoh terkonfirmasi pada log v2: `naylorantiques[.]com/...`). Tanpa informasi *host* eksternal (DNS/WHOIS/umur domain, sertifikat TLS, maupun DOM HTML), model hanya memiliki sedikit sinyal leksikal untuk membedakan domain *phishing* polos dari situs bisnis kecil yang sah.
* **False Positive (*benign* salah diblokir):** Hanya **23 dari 1.266 FP (1,8%)** yang memuat kata kunci autentikasi/merek; **1.243 FP lainnya (98,2%)** tidak mengandung kata kunci tersebut. Empat contoh FP *bare domain* yang terkonfirmasi pada log *v2 Fold 1* meliputi `cswisdom[.]com`, `gothiclolitawigs[.]deviantart[.]com`, `fisherpaykel[.]com`, dan `518fever[.]com`, yang cenderung tersaring karena pola karakter langka/mirip domain *phishing* polos pada ruang fitur *character n-gram*.

### E. Keterbatasan Penelitian

Beberapa keterbatasan metodologis dan teknis perlu diperhatikan dalam menginterpretasi temuan ini:
1. **Pengelompokan domain publik privat (`include_psl_private_domains=False`):** Konfigurasi *default* `tldextract` menyatukan sub-domain pengguna berbeda pada layanan *hosting* bersama (`blogspot.com`, `000webhostapp.com`, `pastehtml.com`) ke dalam satu `reg_domain`, yang turut memperbesar ukuran *Fold 5* (29,99% dataset) dan memperlebar SD *Group Split*.
2. **Skor *margin* dan *cold-cache jitter*:** Nilai ambang batas `LinearSVC` adalah *margin* `decision_function` (belum dikalibrasi menjadi probabilitas via *Platt scaling*). Latensi *End-to-End* diukur satu kali per *fold* tanpa *warm-up*, sehingga rentan fluktuasi *cache* dan beban CPU sementara.
3. **Konfigurasi fitur dan parameter minor:** Fitur `has_non_std_port` tercatat memiliki rata-rata mendekati/sama dengan 0 sehingga perlu diuji ulang pada kasus valid (mis. `:8080`) dan dicek variansinya; `analyzer="char_wb"` pada string URL tanpa spasi beroperasi efektif sebagai satu token dengan bantalan spasi di tepi awal/akhir URL; serta parameter `eval_metric="aucpr"` pada `XGBClassifier` tidak aktif selama `eval_set` tidak diteruskan saat `.fit()`.
4. **Pemilihan sampel *Error Analysis* & uji demo:** Pengambilan 5 baris pertama indeks pada Sel 18 (`fp_idx[:5]`, `fn_idx[:5]`) tidak diurutkan berdasarkan skor ekstrem; selain itu, demo prediksi pada URL populer bersifat uji ilustratif kualitatif semata dan bukan bukti generalisasi *zero-day* karena domain populer berpotensi berada di data latih *Fold 1*.
5. **Keterbatasan *zero-fetch* dan pergeseran temporal:** Evaluasi berbasis satu dataset statis (2021) belum menangkap adaptasi taktik penyerang terbaru (*concept drift*) maupun sinyal reputasi/konten halaman.

---

## V. Kesimpulan dan Saran Pengembangan

Penelitian ini membuktikan bahwa audit integritas data dan evaluasi anti-*domain leakage* (`eTLD+1`) sangat krusial sebelum mempercayai performa deteksi URL *phishing*. Pada `malicious_phish.csv` (651.191 baris), ditemukan **96.005 baris anomali (14,74%)** pada indeks `>= 555.186` yang mengindikasikan label *benign* dan *phishing* tertukar. Pada 422.734 URL bersih (ketimpangan 8,76:1), evaluasi *Random Split* menggelembungkan PR-AUC sebesar **+0,0219 hingga +0,0732** dan F1 *Tuned* sebesar **+0,0089 hingga +0,0803** sekaligus menyamarkan SD PR-AUC sebesar **6,7×–18,6×** dibanding evaluasi 5-*fold* `StratifiedGroupKFold` berbasis `eTLD+1`.

Pada skenario *Group Split* bebas kebocoran, model hibrida **SVM + TF-IDF Char** memberikan performa tertinggi (**PR-AUC 0,8791 ± 0,0107**; **ROC-AUC 0,9775 ± 0,0032**; **F1 *Tuned* 0,7784 ± 0,0167**; *Fold 1 FPR* **1,89%**), dengan kontribusi fitur leksikal sebesar **+0,0288 PR-AUC** di atas *TF-IDF Char Only*. Namun, profil latensi *End-to-End* menunjukkan *trade-off* operasional yang nyata: **XGBoost** unggul dalam kecepatan (**64,01 ms/1.000 URL**; ~15.623 URL/detik) dibanding **SVM + TF-IDF Char** (**171,35 ms/1.000 URL**; 2,68× lebih lambat), di mana 99,82%–99,85% beban model linear/TF-IDF berada pada prapemrosesan string.

Saran pengembangan selanjutnya mencakup: (1) mengaktifkan `include_psl_private_domains=True` pada `tldextract` untuk pemisahan *subdomain* layanan *hosting* bersama secara adil; (2) mengoptimalkan jalur ekstraksi fitur (kompilasi *regex*/*multiprocessing*/Cython) serta *caching* matriks TF-IDF per *fold* dan pengukuran latensi berulang berbasis *warm-up* + median; (3) menguji kalibrasi probabilitas pada `LinearSVC` serta arsitektur *cascade* **XGBoost → SVM + TF-IDF Char**; (4) menambahkan validasi lintas-dataset (*cross-dataset* & *temporal split*) pada *feed phishing* terkini; serta (5) membandingkan model hibrida dengan *lightweight transformer* atau pengayaan pasif (WHOIS/umur domain/DNS) khusus untuk menekan 43,0% FN *bare domain*.

---

## Daftar Pustaka

[1] S. Kapoor and A. Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science," *Patterns*, vol. 4, no. 9, Art. no. 100804, 2023, doi: 10.1016/j.patter.2023.100804.

[2] M. Siddhartha, *Malicious URLs Dataset*, Kaggle, 2021. [Online]. Available: https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset

[3] F. Rahmawati, F. A. Rafrastara, W. Ghozi, R. Rakhmat Sani, C. Umam, and A. Alomoush, "A Robust Phishing URL Detection Using Enhanced Lexical Features and Comparative Machine Learning Models," *Journal of Applied Informatics and Computing (JAIC)*, vol. 10, no. 5, pp. 4237–4249, Oct. 2026, doi: 10.30871/jaic.v10i5.14070.

[4] J. Alharbi, M. Bayousef, and H. Almisbahi, "URL-based phishing detection using XGBoost with engineered features," *Indonesian Journal of Electrical Engineering and Computer Science*, vol. 43, no. 3, pp. 908–927, Sept. 2026, doi: 10.11591/ijeecs.v43.i3.pp908-927.

[5] J. D. Duarte *et al.*, "Machine Learning for Early Detection of Phishing URLs in Parked Domains: An Approach Applied to a Financial Institution," *IEEE Access*, vol. 13, 2025, doi: 10.1109/ACCESS.2025.3599454.

[6] P. R. E. Gabriel, A. P. Sari, and A. Junaidi, "Phishing URL Detection Using TF-IDF Character N-Gram and Complement Naive Bayes," *bit-Tech*, vol. 9, no. 1, pp. 51–62, Aug. 2026, doi: 10.32877/bt.v9i1.3788.

[7] H. B. Krisanti and C. Umam, "Comparative Analysis of TinyBERT, SVM, and Char-CNN Models for Phishing URL Detection," *Sistemasi: Jurnal Sistem Informasi*, vol. 15, no. 5, pp. 1721–1730, 2026, doi: 10.32520/stmsi.v15i5.6345.

[8] H. He and E. A. Garcia, "Learning from Imbalanced Data," *IEEE Transactions on Knowledge and Data Engineering*, vol. 21, no. 9, pp. 1263–1284, 2009, doi: 10.1109/TKDE.2008.239.

[9] T. Saito and M. Rehmsmeier, "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets," *PLOS ONE*, vol. 10, no. 3, Art. no. e0118432, 2015, doi: 10.1371/journal.pone.0118432.

[10] L. Breiman, "Random Forests," *Machine Learning*, vol. 45, no. 1, pp. 5–32, 2001, doi: 10.1023/A:1010933404324.

[11] T. Chen and C. Guestrin, "XGBoost: A Scalable Tree Boosting System," in *Proc. 22nd ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining*, 2016, pp. 785–794, doi: 10.1145/2939672.2939785.

[12] F. Pedregosa *et al.*, "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, no. 85, pp. 2825–2830, 2011. [Online]. Available: https://jmlr.org/papers/v12/pedregosa11a.html