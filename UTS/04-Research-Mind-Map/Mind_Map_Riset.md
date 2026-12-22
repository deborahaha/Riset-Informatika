# Mind Map Riset

```mermaid
mindmap
  root((Deteksi URL Phishing<br/>Anti-Domain Leakage))
    Audit & Data
      malicious_phish.csv (651.191 baris)
      Buang Blok 4* & 5* (96.005 baris)
      422.734 URL Bersih (89,75% vs 10,25%)
      Tanpa Web Fetching
    Fitur
      34 Fitur Leksikal & Struktural
      Parser eTLD+1 Offline (tldextract)
      TF-IDF Karakter (Model Hibrida)
    Eksperimen 5-Fold
      Random Split (Ada Leakage)
      Group Split eTLD+1 (Anti-Leakage)
      5 Model: Linear SVM, RF, XGB, TF-IDF, Hybrid
      Threshold Tuning Internal
    Evaluasi & Analisis
      PR-AUC (Metrik Utama) & ROC-AUC
      F1 Tuned & Confusion Matrix
      Error Analysis (URL Defang)
      Latensi Model-Only vs End-to-End
