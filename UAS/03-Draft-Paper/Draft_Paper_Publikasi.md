# Audit Integritas Data dan Evaluasi Anti-Domain Leakage (eTLD+1) pada Deteksi URL Phishing Berbasis Fitur Leksikal dan TF-IDF Karakter

**Deborah Christian Lewi**  
Program Studi Informatika, UPN "Veteran" Jawa Timur 
NPM: 23081010050 | Email: 23081010169

---

## Abstrak
Evaluasi deteksi URL *phishing* berbasis pembelajaran mesin pada dataset publik kerap rentan terhadap kebocoran domain (*domain leakage*) ketika URL dari domain terdaftar (*eTLD+1*) yang sama tersebar di data latih dan data uji. Penelitian ini melakukan audit integritas data secara menyeluruh terhadap *Malicious URLs Dataset* (`malicious_phish.csv`, 651.191 baris) tanpa mengakses konten web aktif (*zero-fetch*), serta membandingkan evaluasi *Random Split* (5-*fold* `StratifiedKFold`) terhadap evaluasi anti-kebocoran *Group Split* berbasis `eTLD+1` (5-*fold* `StratifiedGroupKFold`). Audit menemukan 96.005 baris anomali (14,74%) pada indeks `>= 555.186` dengan indikasi kuat label *benign* dan *phishing* tertukar serta karakter rusak. Setelah pembersihan dan kanonisasi URL, diperoleh 422.734 URL bersih (379.400 *benign* / 89,75% vs 43.334 *phishing* / 10,25%; rasio ketimpangan 8,76:1). Lima konfigurasi model dievaluasi: *Linear SVM*, *Random Forest*, *XGBoost*, *TF-IDF Char Only*, dan model hibrida *SVM + TF-IDF Char*. Penutupan *domain leakage* menyebabkan penurunan rata-rata PR-AUC sebesar 0,0219 hingga 0,0732 (serta F1 Tuned sebesar 0,0089 hingga 0,0803) dibandingkan *Random Split*, sekaligus mengungkap lonjakan simpangan baku PR-AUC sebesar 6,7× hingga 18,6× akibat pergeseran distribusi kelas lintas grup domain. Model hibrida **SVM + TF-IDF Char** meraih performa terbaik pada *Group Split* dengan rata-rata 5-*fold* PR-AUC `0,8791 ± 0,0107`, ROC-AUC `0,9775 ± 0,0032`, F1 Tuned `0,7784 ± 0,0167`, Precision `0,7829`, dan Recall `0,7790` (pada *Fold 1 Group Split*: Accuracy `94,52%`, FPR `1,89%`, FNR `29,49%`). Meskipun latensi *Model-Only* sangat rendah (`0,25 ms / 1.000 URL`), pengukuran *End-to-End* dari URL mentah menunjukkan *overhead* prapemrosesan menaikkan latensinya menjadi `171,35 ms / 1.000 URL`, atau 2,68× lebih lambat dibandingkan *XGBoost* (`64,01 ms / 1.000 URL`).

**Kata Kunci:** *phishing URL detection*, *domain leakage*, *eTLD+1*, *StratifiedGroupKFold*, *TF-IDF character n-gram*, *lexical features*.

---

## I. Pendahuluan
Serangan *phishing* tetap menjadi salah satu ancaman siber paling persisten karena memanfaatkan manipulasi tautan untuk menipu pengguna agar menyerahkan kredensial atau data sensitif. Pendekatan deteksi berbasis teks URL secara lokal (*zero-fetch*) semakin relevan untuk *browser extension*, *email gateway*, maupun perangkat terbatas karena tidak perlu melakukan *HTTP request* ke situs target yang berpotensi memuat *exploit* atau berubah tampilan setelah dilaporkan.

Meskipun banyak studi melaporkan kinerja tinggi pada dataset URL publik, validitas eksternal model sering kali terlalu optimistis akibat dua celah metodologis. Pertama, pembagian data secara acak menempatkan beberapa URL dari domain (*eTLD+1*) yang sama pada data latih sekaligus data uji (*domain leakage*), sehingga model menghafal nama domain alih-alih pola *phishing* yang dapat digeneralisasi ke domain baru. Kedua, kualitas label pada dataset gabungan publik jarang diaudit secara per segmen indeks sebelum pelatihan. Selain itu, pengukuran efisiensi kerap hanya melaporkan waktu prediksi matriks (*Model-Only*) tanpa menyertakan beban *parsing* dan ekstraksi fitur dari URL mentah (*End-to-End*).

Penelitian ini menjawab tiga pertanyaan: (1) bagaimana integritas label pada `malicious_phish.csv` secara kuantitatif, (2) seberapa besar dampak *domain leakage* pada lima model klasifikasi ketika dievaluasi dengan *Group Split eTLD+1*, dan (3) bagaimana *trade-off* antara akurasi deteksi serta latensi *Model-Only* vs *End-to-End*.

## II. Tinjauan Pustaka & Posisi Penelitian
Penelitian deteksi URL *phishing* berbasis fitur leksikal dan pembelajaran mesin telah banyak mengeksplorasi dataset publik, termasuk *Malicious URLs Dataset* [1]. Rahmawati et al. [5] menguji fitur leksikal yang diperkaya pada dataset Kaggle yang sama menggunakan *stratified 5-fold cross-validation* dan pelaporan PR-AUC, dengan akurasi mencapai 95,47% (*Random Forest*), 97,86% (*XGBoost*), dan 98,59% (*CNN-LSTM*). Alharbi, Bayousef, dan Almisbahi [6] merancang 40 fitur rekayasa URL dengan *XGBoost* pada gabungan data Kaggle dan Mendeley (56.369 URL *phishing* dan 39.367 *legitimate*), meraih akurasi 98% dengan waktu komputasi rata-rata $1{,}6977 \times 10^{-6}$ detik/URL (respons *online* 0,026225 detik/URL), namun belum menggabungkannya dengan representasi karakter TF-IDF. Di sisi domain baru dan terparkir, Duarte et al. [9] menerapkan *LightGBM* pada 211.659 URL berbasis pemantauan SSL dengan *10-fold CV* pada data seimbang (*recall* 96,02%, akurasi 97,28%), yang berbeda dari skenario *zero-fetch* berdistribusi timpang.

Untuk menangkap pola *obfuscation* dan variasi morfologi string URL di luar fitur tabulasi manual, beberapa studi memanfaatkan representasi *character n-gram*. Gabriel, Sari, dan Junaidi [7] menggabungkan TF-IDF *character n-gram* dan *Complement Naive Bayes* pada URL dari Kaggle dan GitHub disertai validasi, normalisasi, dan deduplikasi. Sementara itu, Krisanti dan Umam [8] membandingkan *TinyBERT* (akurasi 0,9925; *recall* 0,9512; F1 0,9387) terhadap *SVM char n-gram*, *Random Forest* leksikal, dan *Char-CNN* pada subset 49.750 URL terbinarisasi menggunakan pembagian *stratified* 70–15–15% dan evaluasi ROC/PR.

Dari sisi metodologi evaluasi, He dan Garcia [3] serta Saito dan Rehmsmeier [12] menegaskan bahwa metrik *Accuracy* dan kurva ROC dapat menyamarkan kelemahan deteksi kelas minoritas pada distribusi tidak seimbang, sehingga **PR-AUC** (*Precision–Recall*) lebih informatif. Lebih lanjut, Kapoor dan Narayanan [4] menyoroti bahwa *data leakage*—termasuk kebocoran unit observasi yang berelasi lintas partisi latih dan uji—secara sistematis menggelembungkan metrik performa dan mengganggu reproduksibilitas penelitian pembelajaran mesin. Berbeda dari studi [5]–[9] yang umumnya mengandalkan pembagian acak/*stratified* tanpa audit blok indeks data, penelitian ini memosisikan kontribusinya melalui tiga pilar dalam satu protokol *zero-fetch* yang dapat direproduksi: (1) audit integritas blok indeks `malicious_phish.csv` sebelum pelatihan, (2) kuantifikasi *domain leakage gap* lewat evaluasi berpasangan 5-*fold* `StratifiedKFold` vs `StratifiedGroupKFold` berbasis `eTLD+1` pada lima model (*Linear SVM*, *Random Forest* [2], *XGBoost* [10], *TF-IDF Char Only*, dan hibrida *SVM + TF-IDF Char*, diimplementasikan dengan *Scikit-learn* [11]), serta (3) audit latensi setara (*Model-Only* vs *End-to-End*) dan *error analysis* berbasis URL ter-*defang*.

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

### A. Perbandingan Performa 5-Fold: *Random Split* vs *Group Split* (`eTLD+1`)
Tabel I menyajikan perbandingan rata-rata dan simpangan baku (Mean ± SD) lintas 5-*fold* antara evaluasi *Random Split* (`StratifiedKFold`) dan evaluasi anti-kebocoran *Group Split* (`StratifiedGroupKFold` berbasis `eTLD+1`), disertai selisih penurunan akibat penutupan *domain leakage* ($\Delta = \text{Group} - \text{Random}$).

**Tabel I.** Perbandingan Kinerja 5-*Fold Cross-Validation* pada Kelas *Phishing* (`1`)

| Model | Random PR-AUC (± SD) | Group PR-AUC (± SD) | Selisih PR-AUC ($\Delta$) | Random F1 Tuned (± SD) | Group F1 Tuned (± SD) | Selisih F1 ($\Delta$) | Group ROC-AUC (± SD) | Group Precision / Recall (Mean) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM | 0,6182 ± 0,0041 | 0,5963 ± 0,0764 | −0,0219 | 0,5463 ± 0,0033 | 0,5374 ± 0,0352 | −0,0089 | 0,9008 ± 0,0206 | 0,4355 / 0,7164 |
| Random Forest | 0,7710 ± 0,0017 | 0,6978 ± 0,0114 | −0,0732 | 0,6644 ± 0,0015 | 0,6138 ± 0,0064 | −0,0506 | 0,9322 ± 0,0165 | 0,6316 / 0,6018 |
| XGBoost | 0,8075 ± 0,0026 | 0,7390 ± 0,0251 | −0,0685 | 0,7041 ± 0,0044 | 0,6334 ± 0,0346 | −0,0707 | 0,9400 ± 0,0145 | 0,7025 / 0,5991 |
| TF-IDF Char Only | 0,9226 ± 0,0016 | 0,8503 ± 0,0151 | −0,0723 | 0,8347 ± 0,0022 | 0,7544 ± 0,0171 | −0,0803 | 0,9689 ± 0,0075 | 0,7910 / 0,7255 |
| **SVM + TF-IDF Char** | **0,9318 ± 0,0015** | **0,8791 ± 0,0107** | **−0,0527** | **0,8431 ± 0,0023** | **0,7784 ± 0,0167** | **−0,0647** | **0,9775 ± 0,0032** | **0,7829 / 0,7790** |

*Catatan: Nilai `± SD` untuk kolom Precision dan Recall (serta ROC-AUC Random Split: Linear SVM `0,9095 ± 0,0007`; Random Forest `0,9561 ± 0,0003`; XGBoost `0,9622 ± 0,0002`; TF-IDF Char Only `0,9876 ± 0,0004`; SVM + TF-IDF Char `0,9891 ± 0,0004`) dapat disalin langsung dari `hasil_eksperimen_summary.csv` bila ingin disajikan penuh.*

Empat temuan utama muncul dari Tabel I:
1. **Dampak *Domain Leakage*:** Pada *Random Split*, rata-rata 77,82% baris uji berbagi `eTLD+1` dengan data latih (rata-rata 13.164 *registered domain* tumpang tindih). Ketika kebocoran ini ditutup melalui *Group Split*, seluruh model mengalami penurunan PR-AUC (`−0,0219` hingga `−0,0732`) dan F1 Tuned (`−0,0089` hingga `−0,0803`), sekaligus menunjukkan penurunan ROC-AUC sebesar `−0,0087` hingga `−0,0239`.
2. **Ketidakstabilan Lintas Grup Domain (Anomali Fold 5):** Simpangan baku PR-AUC pada *Group Split* melonjak **6,7×** (*Random Forest*), **7,1×** (*SVM + TF-IDF Char*), **9,4×** (*TF-IDF Char Only*), **9,7×** (*XGBoost*), hingga **18,6×** (*Linear SVM*) dibandingkan *Random Split*. Lonjakan ini terutama dipicu oleh **Fold 5** yang membengkak menjadi 126.778 baris (29,99% dataset) dengan rasio *phishing* anjlok ke 6,75% (dibandingkan 13,01% pada Fold 1 dan 10,49%–12,04% pada Fold 2–4), akibat dominasi domain *benign* bervolume besar (`wikipedia.org` 12.876 URL, `youtube.com` 8.626, `facebook.com` 8.304, `blogspot.com` 7.450) serta konfigurasi bawaan `tldextract` (`include_psl_private_domains=False`).
3. **Ablasi Fitur Leksikal & TF-IDF Karakter:** Pada *Group Split*, penambahan 34 fitur leksikal di atas *TF-IDF Char Only* (**SVM + TF-IDF Char** vs **TF-IDF Char Only**) memberikan kenaikan konsisten sebesar **+0,0288 PR-AUC**, **+0,0086 ROC-AUC**, dan **+0,0240 F1 Tuned**. Dibandingkan *XGBoost* (model tabulasi terbaik), model hibrida unggul jauh sebesar **+0,1401 PR-AUC** dan **+0,1450 F1 Tuned**.
4. **Efek *Threshold Tuning* Internal:** Tanpa penyesuaian ambang batas (*default*), F1 rata-rata *XGBoost* pada *Group Split* (`0,5553`) justru sedikit tertinggal dari *Random Forest* (`0,5592`) karena `scale_pos_weight` menggeser probabilitas ke arah *recall*. Pencarian *threshold* optimal secara internal pada partisi validasi (*tanpa menyentuh data uji*) menaikkan F1 di semua model: *Linear SVM* (`0,5080 → 0,5374`, `+0,0294`), *Random Forest* (`0,5592 → 0,6138`, `+0,0546`), *XGBoost* (`0,5553 → 0,6334`, `+0,0781`), *TF-IDF Char Only* (`0,6896 → 0,7544`, `+0,0648`), dan *SVM + TF-IDF Char* (`0,7281 → 0,7784`, `+0,0503`).

**Tabel II.** *Confusion Matrix* dan Metrik Klasifikasi pada *Fold 1 Group Split* ($N = 76.852$: 66.851 *benign*, 10.001 *phishing* / 13,01%)

| Model (*Threshold* Fold 1) | TN / FP | FN / TP | Accuracy | Precision | Recall | F1 | FPR | FNR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Linear SVM (*margin* ≥ 0,523) | 60.810 / 6.041 | 3.579 / 6.422 | 87,48% | 0,5153 | 0,6421 | 0,5718 | 9,04% | 35,79% |
| Random Forest (*prob* ≥ 0,784) | 64.510 / 2.341 | 4.632 / 5.369 | 90,93% | 0,6964 | 0,5368 | 0,6063 | 3,50% | 46,32% |
| XGBoost (*prob* ≥ 0,849) | 65.069 / 1.782 | 4.427 / 5.574 | 91,92% | 0,7577 | 0,5573 | 0,6423 | 2,67% | 44,27% |
| TF-IDF Char Only (*margin* ≥ 0,736) | 65.570 / 1.281 | 3.319 / 6.682 | 94,01% | 0,8391 | 0,6681 | 0,7439 | 1,92% | 33,19% |
| **SVM + TF-IDF Char (*margin* ≥ 0,6574)** | **65.585 / 1.266** | **2.949 / 7.052** | **94,52%** | **0,8478** | **0,7051** | **0,7699** | **1,89%** | **29,49%** |

*(Perlu ditegaskan bahwa ambang batas pada varian `LinearSVC` merupakan jarak margin `decision_function`, bukan probabilitas pada rentang $[0, 1]$.)*

### B. Evaluasi Latensi: *Model-Only* vs *End-to-End*
Untuk perbandingan yang setara (*apple-to-apple*), Tabel III membandingkan waktu inferensi *Model-Only* (matriks fitur siap pakai) terhadap *End-to-End* (dimulai dari string URL mentah hingga prediksi pada sampel $n = 20.000$ URL) pada *Group Split*.

**Tabel III.** Rata-Rata Latensi Inferensi per 1.000 URL (*Group Split*)

| Model | *Model-Only* (ms / 1k URL) | *End-to-End* (ms / 1k URL) | Rasio *E2E / Model* | Estimasi *Throughput* E2E (URL/detik) |
| :--- | :---: | :---: | :---: | :---: |
| Linear SVM | 0,11 | 71,63 | 651,2× | ~13.961 |
| Random Forest | 10,58 | 74,40 | 7,0× | ~13.441 |
| **XGBoost** | 4,56 | **64,01** | 14,0× | **~15.623** |
| TF-IDF Char Only | 0,19 | 108,37 | 570,4× | ~9.228 |
| SVM + TF-IDF Char | 0,25 | 171,35 | 685,4× | ~5.836 |

Hampir seluruh beban waktu eksekusi pada model linear/TF-IDF (`99,82%–99,85%`) berasal dari kanonisasi string, *parsing* `eTLD+1`, ekstraksi 34 fitur, dan transformasi TF-IDF. Menambahkan 34 fitur leksikal ke *TF-IDF Char Only* menambah latensi *End-to-End* sebesar `+62,98 ms/1k` (`+58,1%`), menjadikan **SVM + TF-IDF Char** `2,68×` lebih lambat dibanding **XGBoost** (*End-to-End*). Selain itu, pengukuran tunggal (*single-run*) tanpa *warm-up* memicu fluktuasi *cold cache* PSL/CPU yang terlihat jelas pada log *Random Split* (mis. *TF-IDF Char Only* berfluktuasi `96,12–170,78 ms/1k` dan *SVM + TF-IDF Char* `151,25–246,59 ms/1k`), sehingga menjelaskan mengapa rata-rata *End-to-End* *XGBoost* (`64,01 ms`) tampak sedikit lebih cepat daripada *Linear SVM* (`71,63 ms`). Dalam implementasi praktis, **XGBoost** ideal sebagai penyaring tahap awal ber-*throughput* tinggi, sedangkan **SVM + TF-IDF Char** cocok sebagai pengklasifikasi utama/lapisan kedua berpresisi tinggi.

### C. Analisis Kesalahan (*Error Analysis*) & Keterbatasan
Pada *Fold 1 Group Split*, model terbaik **SVM + TF-IDF Char** (*margin* $\ge 0{,}6574$) menghasilkan **1.266 *False Positive* (FP)** dan **2.949 *False Negative* (FN)**:
* **Pola *False Negative* (1.269 / 2.949 atau 43,0% berupa *bare domain*):** Hampir separuh URL *phishing* yang lolos tidak memiliki *path* maupun *query* (`path_length = 0`, `query_length = 0`), memperlihatkan batas alamiah deteksi leksikal murni ketika sinyal konteks halaman (HTML/DOM, DNS, WHOIS, sertifikat SSL) tidak tersedia. Di sisi lain, terdapat pula URL *phishing* ber-*path* panjang acak yang tetap lolos sebagai *benign*—contoh terkonfirmasi dari log *v2 Fold 1* adalah `naylorantiques[.]com/...` (`margin = −1,596`). Fenomena ini berkaitan erat dengan bias koleksi dataset (`host_to_url_ratio` rata-rata awal *phishing* `0,695` vs *benign* `0,398` pada statistik deskriptif $n = 422.864$; `path_query_entropy` *phishing* `1,850` vs *benign* `3,455`).
* **Pola *False Positive* (hanya 23 / 1.266 atau 1,8% memuat `auth_kw`/`brand_kw`):** Mayoritas FP (**98,2%**) justru **tidak** dipicu oleh kata kunci autentikasi atau merek, melainkan karakteristik struktural yang menyerupai pola *bare domain* atau subdomain *phishing*. Empat contoh FP *bare domain* terkonfirmasi pada log *v2 Fold 1* meliputi `cswisdom[.]com`, `gothiclolitawigs[.]deviantart[.]com`, `fisherpaykel[.]com`, dan `518fever[.]com`. *(Lengkapi skor margin masing-masing serta contoh ke-5 FP dan 4 contoh FN lainnya langsung dari output Sel 18 notebook `output_phishing_v2`; pastikan tidak tercampur dengan contoh run v1.)*

Beberapa keterbatasan utama perlu diperhatikan dalam menginterpretasikan hasil ini:
1. **Satu dataset publik & skenario *zero-fetch*:** Evaluasi hanya bertumpu pada `malicious_phish.csv` tanpa verifikasi silang terhadap *feed phishing* terbaru maupun fitur aktif jaringan/konten halaman.
2. **Pengelompokan domain pada layanan *hosting* bersama:** Penggunaan `tldextract` dengan `include_psl_private_domains=False` menyatukan platform multi-pengguna (seperti `blogspot.com`, `000webhostapp.com`, dan `pastehtml.com`) dalam satu grup `reg_domain`, yang turut berkontribusi pada pembengkakan Fold 5.
3. **Keterbatasan fitur & skrip diagnostik:** Fitur `has_non_std_port` bernilai konstan nol pada data bersih, metrik *feature importance* pada *XGBoost* (*gain*) dan *Random Forest* (*MDI / Gini impurity*) tidak dapat dibandingkan langsung secara besaran angka, serta kode ekstraksi contoh di Sel 18 (`fp_idx[:5]` / `fn_idx[:5]`) mengambil lima indeks pertama dataset alih-alih kesalahan dengan skor paling ekstrem.
4. **Uji demo kualitatif:** Uji fungsi `prediksi_url_aman` menggunakan model *Fold 1* bersifat ilustratif karena domain populer dalam daftar uji berpotensi telah berada pada data latih *Fold 1*.

## V. Kesimpulan
Audit integritas data pada `malicious_phish.csv` membuktikan pentingnya pemeriksaan blok indeks sebelum pemodelan, dengan ditemukannya 96.005 baris anomali (14,74%) pada indeks `>= 555.186` yang menyisakan 422.734 URL bersih (89,75% *benign*, 10,25% *phishing*). Penutupan *domain leakage* melalui 5-*fold* `StratifiedGroupKFold` berbasis `eTLD+1` menurunkan skor seluruh model (PR-AUC `−0,0219` hingga `−0,0732`; F1 Tuned `−0,0089` hingga `−0,0803`) serta menyingkap variabilitas performa lintas grup domain sebesar 6,7×–18,6× lebih tinggi dibanding *Random Split*. Model hibrida **SVM + TF-IDF Char** mencapai performa deteksi tertinggi (`PR-AUC 0,8791 ± 0,0107`, `ROC-AUC 0,9775 ± 0,0032`, `F1 Tuned 0,7784 ± 0,0167`, dan FPR `1,89%` pada *Fold 1*), melampaui *XGBoost* (`+0,1401` PR-AUC) maupun *TF-IDF Char Only* (`+0,0288` PR-AUC), namun memiliki latensi *End-to-End* `2,68×` lebih lambat daripada *XGBoost* (`171,35` vs `64,01 ms / 1.000 URL`). Pengembangan lanjutan disarankan menguji `include_psl_private_domains=True`, mengoptimalkan *caching* TF-IDF dan pengukuran latensi berbasis *warm-up/median*, menyortir *error analysis* berdasarkan skor paling ekstrem, serta menambahkan validasi lintas dataset eksternal.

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
