# Deskripsi Dataset & Rencana Rekayasa Fitur

## 1. Sumber Dataset
* **Nama:** *Malicious URLs Dataset* (Manu Siddhartha, 2021)
* **Tautan Resmi:** https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset
* **Ukuran Mentah:** 651.191 baris, 2 kolom (`url`, `type`: *benign*, *defacement*, *phishing*, *malware*).
* **Kebijakan Keamanan Repositori:** File mentah `malicious_phish.csv` **tidak diunggah** ke GitHub karena memuat tautan aktif; repositori hanya menyimpan artefak fitur numerik terkompresi (`phishing_features_cleaned.csv.gz`) dan ringkasan evaluasi.

## 2. Audit Integritas & Pembersihan Data
* Penyaringan fokus biner (*benign* vs *phishing*) dan audit segmen indeks baris mengidentifikasi **96.005 baris anomali (14,74%)** pada blok akhir (`>= 555.186`, Blok 4* dan Blok 5*) yang menunjukkan indikasi pertukaran label dan kerusakan karakter.
* Setelah pembuangan blok anomali, kanonisasi entitas HTML/skema/awalan `www.`, serta deduplikasi, tersisa **422.734 URL bersih**:
  * **Benign (0):** 379.400 URL (`89,75%`)
  * **Phishing (1):** 43.334 URL (`10,25%`)

## 3. Rencana 34 Fitur Leksikal & Struktural
Fitur diekstraksi secara lokal tanpa koneksi jaringan menggunakan parser `eTLD+1` offline (`tldextract`, `include_psl_private_domains=False`):
* **Panjang & Proporsi:** `url_length`, `host_length`, `path_length`, `query_length`, `path_to_url_ratio`, `host_to_url_ratio`, `tld_length`.
* **Struktur Host & Path:** `num_subdomains`, `num_path_segments`, `num_query_params`, `host_hyphens`, `host_digits`.
* **Kemunculan Karakter & Rasio:** `count_dots`, `count_hyphens`, `count_underscores`, `count_slashes`, `count_question`, `count_equal`, `count_ampersand`, `count_at`, `count_percent`, `count_digits`, `digit_ratio`, `special_char_ratio`.
* **Indikator Risiko & Entropi:** `has_ip_address`, `has_non_std_port`, `has_double_slash_path`, `is_url_shortener`, `longest_token_len`, `has_long_hex_token`, `host_entropy`, `path_query_entropy`, `auth_kw_count`, `brand_in_sub_or_path`.
* **Komponen Tambahan Hibrida:** Representasi TF-IDF karakter yang digabungkan dengan fitur numerik terstandarisasi pada model **SVM + TF-IDF Char**.
