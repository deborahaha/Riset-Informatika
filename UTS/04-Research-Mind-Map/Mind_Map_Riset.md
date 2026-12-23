# Research Mind Map

```mermaid
mindmap
  root((Deteksi URL Phishing Zero-Fetch))
    Latar Belakang
      Aman tanpa buka web
      Risiko data tertukar
      Bahaya domain leakage
    Data & Audit
      651.191 baris Kaggle
      Buang 96.005 anomali
      Bersih 422.734 URL
    Metode
      34 fitur leksikal + TF-IDF
      5 model komparasi
      Group Split eTLD+1
    Hasil Utama
      Random Split bocor 77,8%
      Terbaik SVM + TF-IDF Char
      Tercepat XGBoost E2E
    Kesimpulan
      Wajib audit & Group Split
      Solusi cascade 2 tahap

```
