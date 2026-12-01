# Proposal Project Akhir MLOps — Kelompok 7

**Prediksi Status SLA Pengiriman Pos Berbasis Machine Learning dengan Pipeline MLOps dan Experiment Tracking**

Program Studi Sains Data — Institut Teknologi Sumatera

## 1. Identitas dan pembagian tugas

| Nama | NIM | Peran (usulan) |
|---|---|---|
| Rahma Oktavia Albar | 123450003 | Koordinator, CI/CD dan integrasi (K5) |
| Ahmad Rizqi | 122450138 | Data Engineering (K1) |
| Zahra Putri Salsabilla | 123450026 | Eksperimen dan Registry (K2–K3) |
| Kharisma Mustika | 123450034 | Serving dan Docker (K4) |
| Rafi Diva Efangga | 123450001 | Monitoring dan Retraining (K6–K7) |

## 2. Rumusan masalah dan pengguna

Ketepatan waktu pengiriman merupakan indikator pemenuhan Service Level Agreement (SLA). Proyek ini merancang sistem prediksi status SLA sebelum hasil akhir pengiriman diketahui untuk membantu tim operasional logistik mengidentifikasi risiko ketidakterpenuhan SLA.

Rumusan masalah: (1) bagaimana membangun model klasifikasi status SLA berdasarkan fitur yang tersedia saat prediksi; (2) bagaimana mengintegrasikan versioning, experiment tracking, registry, serving dan pengujian; serta (3) bagaimana mendeteksi drift, mengevaluasi performa dan memperbarui model melalui retraining?

## 3. Dataset dan simulasi data baru

Dataset `data_sla_clean.csv` berisi 1.445 baris dan 13 kolom, dengan 641 data Memenuhi SLA dan 804 data Tidak Memenuhi SLA. Sumber asli, periode pengambilan dan izin/lisensi penggunaan masih perlu dikonfirmasi oleh kelompok.

Target `status_sla` dikodekan menjadi 0 (Memenuhi SLA) dan 1 (Tidak Memenuhi SLA). Pada seluruh data, `selisih_sla = final_swp - sla_day`; status tidak memenuhi SLA berlaku jika selisih positif. `final_swp` dan `selisih_sla` tidak digunakan sebagai fitur untuk mencegah data leakage.

Kandidat fitur: `kprk_tujuan`, `kodepos_tujuan`, `sla_day`, `product`, dan `regional`, dengan konfirmasi ketersediaan saat prediksi. Identitas pengiriman/pelanggan, kolom konstan dan target dikeluarkan dari input baseline. Preprocessing di-fit hanya pada data latih; kode lokasi diperlakukan sebagai kategori.

Karena tidak ada kolom tanggal, digunakan stratified random split (seed 42): training 867, validation 144, testing 145, dan batch baru 289 baris. Batch baru ditahan dari training v1; sebagian dipisahkan untuk evaluasi independen v1–v2. Perubahan komposisi produk atau regional disimulasikan secara terdokumentasi untuk monitoring. Data divalidasi dan dilacak melalui DVC dengan penyimpanan berakses terbatas.

## 4. Model, metrik dan kriteria promosi

Algoritma: Logistic Regression (baseline), Random Forest dan XGBoost. Minimal 10 run MLflow mencatat parameter, metrik train/validation, versi data, Git commit dan artefak; tuning menggunakan Optuna dengan nested runs.

Metrik utama adalah F1-score kelas Tidak Memenuhi SLA, didukung accuracy, precision, recall, ROC-AUC dan confusion matrix. Usulan ambang minimum F1 adalah 0,70, ditetapkan sebelum evaluasi resmi setelah disepakati kelompok. Retraining dipicu jika PSI > 0,20 atau F1 turun > 0,05 (absolut) ketika label tersedia. Challenger dipromosikan hanya jika melampaui F1 champion pada evaluasi independen yang sama, mencapai ambang minimum dan lolos QA. Target durasi retraining kurang dari 15 menit.

## 5. Rencana arsitektur MLOps

```mermaid
flowchart LR
    A[Data dan DVC K1] --> B[Training dan MLflow K2]
    B --> C[Registry K3]
    C --> D[FastAPI Docker K4]
    D --> E[Log dan Evidently K6]
    A --> E
    E --> F{Trigger?}
    F -->|Ya| G[Retraining K7]
    G --> H{Lolos promosi?}
    H -->|Ya| C
    H -->|Tidak| D
    F -->|Tidak| D
    I[CI dan testing K5] -.-> B
    I -.-> D
    I -.-> G
```

API memuat alias `champion`, menyediakan `/health` dan `/predict`, serta menyimpan log prediksi tanpa identitas pribadi. GitHub Actions menjalankan Ruff, pytest (data, model, API) dan Docker build pada push/PR. Monitoring menggunakan Evidently dan/atau PSI; model hasil retraining dicatat sebagai `challenger` sebelum promosi.

## 6. Milestone

| Milestone | Waktu | Luaran |
|---|---|---|
| M1 | Minggu 13 | Proposal, data, metrik, arsitektur |
| M2 | Minggu 14 | K1–K4 berjalan |
| M3 | Minggu 15 | K1–K7, laporan, slide, video dan live demo |
