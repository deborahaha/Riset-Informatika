# Research Mind Map

```mermaid
mindmap
  root((Deteksi URL Phishing Anti-Domain Leakage))
    Audit dan Data
      malicious_phish csv 651191 baris
      Buang Blok 4 dan 5 sejumlah 96005 baris
      422734 URL bersih benign 89.75 phishing 10.25
      Tanpa membuka konten web aktif
    Rekayasa Fitur
      34 fitur leksikal dan struktural murni
      Parser eTLD+1 offline tldextract
      TF-IDF karakter untuk model hibrida
    Protokol Eksperimen 5-Fold
      StratifiedKFold Random Split ada leakage
      StratifiedGroupKFold eTLD+1 anti-leakage
      Linear SVM Random Forest XGBoost
      TF-IDF Char Only dan SVM plus TF-IDF Char
      Threshold tuning internal pada validasi
    Evaluasi dan Analisis
      PR-AUC metrik utama dan ROC-AUC
      F1 Tuned FPR FNR Confusion Matrix
      Error analysis dengan URL defang
      Latensi Model-Only vs End-to-End
    Peluang Pengembangan
      Uji include_psl_private_domains True
      Optimasi ekstraksi fitur End-to-End
      Validasi lintas dataset eksternal
```
