# Indonesia-Fashion-ABSA (ABSA-FMI)

[![IEEE Xplore](https://img.shields.io/badge/IEEE%20Xplore-10.1109%2FICVEE71133.2026.11766515-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11766515)
[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian)
[![Hugging Face Model](https://img.shields.io/badge/Hugging%20Face-Model%20Weights-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention)
[![Hugging Face Space](https://img.shields.io/badge/Hugging%20Face-Backend%20API-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://absa-lstm-project.vercel.app/)
[![HKI DJKI](https://img.shields.io/badge/HKI%20DJKI-001433941-2E7D32)](docs/ABSA-FMI_System_Manual_Book.pdf)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY%204.0-blue.svg)](LICENSE)

*Read this README in [English](README.md).*

**Indonesia-Fashion-ABSA** (**ABSA-FMI**: *Aspect-Based Sentiment Analysis Fashion Marketplace Indonesia*) adalah repositori riset terbuka, korpus ulasan e-commerce berbahasa Indonesia yang teranotasi, serta pipeline deep learning untuk **pemahaman sentimen multi-aspek** pada ulasan produk fashion di marketplace Indonesia.

Sistem ini mengklasifikasikan sentimen secara simultan pada **enam aspek produk** menggunakan arsitektur **Multi-Output LSTM** dengan **Additive Attention** dan representasi kata **Word2Vec 200 dimensi**, dilatih dengan **focal loss**, **class-balanced weighting**, dan **augmentasi sinonim**:

1. **Kualitas** (*Quality*)
2. **Bahan** (*Material*)
3. **Ukuran** (*Size*)
4. **Desain** (*Design*)
5. **Warna** (*Color*)
6. **Kenyamanan** (*Comfort*)

Setiap aspek diklasifikasikan ke dalam tiga kelas: **`Positive`**, **`Negative`**, atau **`Not Assessed`** (ketiadaan penilaian aspek—mencakup ulasan yang tidak menyebut aspek atau menyebutnya tanpa kandungan evaluatif—bukan sentimen netral).

---

## Publikasi Ilmiah & Sitasi

Repositori ini mendampingi artikel ilmiah yang telah terbit pada prosiding **The 9th IEEE International Conference on Vocational Education and Electrical Engineering (ICVEE 2026)**:

> **Fajar Romadhan, Ari Muzakir, Usman Ependi, and Andri**, *"Attention-Enhanced Multi-Output LSTM for Multi-Aspect Sentiment Understanding in Indonesian Fashion Marketplace,"* dalam **2026 Ninth International Conference on Vocational Education and Electrical Engineering (ICVEE)**, Surabaya, Indonesia, 17–18 September 2026, hlm. 348–353, doi: [10.1109/ICVEE71133.2026.11766515](https://ieeexplore.ieee.org/document/11766515).

Jika Anda menggunakan dataset, notebook, atau metodologi dari proyek ini, mohon sitasi karya berikut:

```bibtex
@inproceedings{romadhan2026attention,
  author    = {Fajar Romadhan and Ari Muzakir and Usman Ependi and Andri},
  title     = {Attention-Enhanced Multi-Output LSTM for Multi-Aspect Sentiment Understanding in Indonesian Fashion Marketplace},
  booktitle = {2026 Ninth International Conference on Vocational Education and Electrical Engineering (ICVEE)},
  year      = {2026},
  pages     = {348--353},
  address   = {Surabaya, Indonesia},
  publisher = {IEEE},
  doi       = {10.1109/ICVEE71133.2026.11766515},
  url       = {https://ieeexplore.ieee.org/document/11766515}
}
```

---

## Struktur Repositori

```text
Indonesia-Fashion-ABSA/
├── dataset/
│   ├── README.md                                # Dataset Card: skema kolom, statistik, protokol anotasi & pemetaan Kaggle
│   ├── reviews_filtered.xlsx                    # 6.158 ulasan Shopee fashion Indonesia hasil penyaringan
│   ├── reviews_labeled.xlsx                     # 6.158 ulasan berlabel 6 aspek produk
│   ├── gold_standard_annotations.csv            # 349 ulasan gold-standard hasil anotasi manual
│   └── inter_annotator_agreement.csv            # 53 catatan adjudikasi kesepakatan antar-anotator
├── notebooks/
│   ├── 01_preprocessing_and_labeling.ipynb      # Pipeline pembersihan teks, validasi topik & pelabelan leksikon
│   └── 02_multi_output_lstm_attention.ipynb     # Pelatihan & evaluasi model Multi-Output LSTM + Additive Attention
├── docs/
│   └── ABSA-FMI_System_Manual_Book.pdf          # Buku panduan teknis & operasional sistem (terdaftar HKI DJKI)
├── CITATION.cff                                 # Metadata sitasi standar GitHub
├── LICENSE                                      # Lisensi MIT (kode/notebook) & CC BY 4.0 (dataset)
├── README.md                                    # Dokumentasi Bahasa Inggris
└── README.id.md                                 # Dokumentasi Bahasa Indonesia
```

Detail skema kolom, distribusi label per aspek, dan pemetaan nama file ke [Dataset Kaggle](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian) tersedia di [`dataset/README.md`](dataset/README.md).

---

## Ringkasan Dataset & Reliabilitas Label

- **Penyaringan Korpus**: Dari **20.209** ulasan mentah Shopee pada lima kategori (*kaos, celana, hoodie, kemeja, sepatu*), dilakukan penyaringan menjadi **6.158** ulasan unik yang valid (**3.633** ulasan berformat template + **2.525** teks bebas; median panjang **10 token**).
- **Pasangan Aspek–Sentimen**: Pelabelan 6.158 ulasan pada 6 aspek menghasilkan **36.948** pasangan aspek-sentimen:
  - **Not Assessed**: `25.879` (`70,0%`)
  - **Positive**: `10.141` (`27,4%`)
  - **Negative**: `928` (`2,51%`)
- **Audit Gold-Standard Manusia**: Dua anotator menilai **349** ulasan secara independen pada seluruh 6 aspek (`2.094` keputusan), mencapai **Cohen's $\kappa = 0,624$** secara keseluruhan (**$\kappa = 0,911$** untuk polaritas sentimen; **$\kappa = 0,391$** untuk keberadaan aspek). Dibandingkan gold standard, pelabel leksikon mereproduksi **86,4%** keputusan manusia (`1.809 / 2.094`).
- **Pembagian Data & Augmentasi**: Pembagian *multilabel stratified* 60/20/20 menjadi **3.694** data latih (`4.133` setelah augmentasi sinonim Word2Vec pada kelas negatif), **1.232** validasi, dan **1.232** data uji.

---

## Hasil Eksperimen (Benchmark)

### 1. Uji Ablasi Bertahap (Test Set, $N = 1.232$)

| Konfigurasi | Accuracy | Macro-F1 | Weighted F1 | Negative F1 |
|---|---:|---:|---:|---:|
| Trivial baseline (kelas mayoritas) | – | 0.2734 | 0.5811 | 0.0000 |
| A. Random embedding (100d) + single LSTM | 0.8891 | 0.6819 | 0.8866 | 0.3653 |
| B. + Pre-trained Word2Vec (200d) | 0.9192 | 0.7333 | 0.9191 | 0.4057 |
| C. + Stacked LSTM, Additive Attention, Focal Loss, CB, EMA | 0.9209 | 0.7536 | 0.9224 | 0.4553 |
| **D. + Penyetelan threshold per aspek (Final)** | **0.9298** | **0.7568** | **0.9286** | **0.4441** |

### 2. Performa Per Aspek (Model Final, Test Set $N = 1.232$)

| Aspek | Accuracy | Macro-F1 | Weighted F1 | Negative F1 | AUC (Pos) | AUC (Neg) | PR-AUC (Neg) | Lift |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Quality (Kualitas) | 0.9196 | 0.7184 | 0.9180 | 0.3750 | 0.9683 | 0.7783 | 0.2905 | 9.9× |
| Material (Bahan) | 0.9334 | 0.8277 | 0.9322 | **0.6207** | 0.9717 | 0.9106 | **0.6337** | 22.3× |
| Size (Ukuran) | 0.9286 | 0.7203 | 0.9297 | 0.4364 | 0.9356 | 0.8772 | 0.4889 | 11.0× |
| Design (Desain) | 0.9075 | 0.7453 | 0.9045 | 0.4444 | 0.9562 | 0.8178 | 0.3569 | **36.6×** |
| Color (Warna) | **0.9554** | **0.8249** | **0.9553** | 0.5484 | **0.9830** | **0.9383** | 0.5830 | 23.2× |
| Comfort (Kenyamanan) | 0.9343 | 0.7044 | 0.9321 | 0.2400 | 0.9681 | 0.7379 | 0.1902 | 14.6× |
| **Rata-rata** | **0.9298** | **0.7568** | **0.9286** | **0.4441** | **0.9638** | **0.8433** | **0.4239** | **19.6×** |

---

## Demo Langsung, API & Dokumentasi

- **Aplikasi Web (Vercel)**: [https://absa-lstm-project.vercel.app/](https://absa-lstm-project.vercel.app/)
- **Bobot Model Pre-trained (Hugging Face Model)**: [https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention](https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention)
- **Backend Inference Space (Hugging Face)**: [https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend](https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend)
- **Dokumentasi API Interaktif (Swagger)**: [https://fajarromadhan-absa-lstm-backend.hf.space/docs](https://fajarromadhan-absa-lstm-backend.hf.space/docs)
- **Mirror Dataset Kaggle**: [https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian)
- **Manual Book Teknis**: [`docs/ABSA-FMI_System_Manual_Book.pdf`](docs/ABSA-FMI_System_Manual_Book.pdf)

---

## Keterbatasan & Riset Lanjutan

1. **Referensi Label Berbasis Aturan**: Label latih selaras dengan penilaian manusia sebesar `86,4%`; skor evaluasi mencerminkan kesesuaian terhadap referensi yang tervalidasi namun belum sempurna.
2. **Ablasi Terbundel**: Konfigurasi C menggabungkan stacked LSTM, additive attention, focal loss, class-balanced weighting, dan EMA sekaligus; isolasi kontribusi individual mekanisme attention menjadi agenda riset lanjutan.
3. **Pembanding Transformer**: Benchmark terhadap model transformer Bahasa Indonesia seperti **IndoBERT** menjadi prioritas berikutnya.
4. **Uji Signifikansi & Generalisasi**: Evaluasi menggunakan satu partisi terstratifikasi; pengujian multi-partisi dan lintas platform marketplace masih terbuka.

---

## Hak Kekayaan Intelektual (HKI)

Dokumentasi teknis dan buku panduan sistem **ABSA-FMI** telah tercatat resmi di **Direktorat Jenderal Kekayaan Intelektual (DJKI)**, Kementerian Hukum dan HAM Republik Indonesia:

- **Judul Ciptaan**: *Manual Book Sistem ABSA-FMI (Aspect-Based Sentiment Analysis Fashion Marketplace Indonesia)*
- **Nomor Pencatatan**: `001433941`
- **Nomor Permohonan**: `EC002026151383`
- **Tanggal Pencatatan**: 21 Agustus 2026
- **Pencipta**: Fajar Romadhan, Ari Muzakir, Usman Ependi
- **Pemegang Hak Cipta**: Fajar Romadhan

---

## Penulis & Profil Akademik

- **Fajar Romadhan** — Program Studi Sistem Informasi, Universitas Bina Darma, Palembang, Indonesia  
  [![ORCID](https://img.shields.io/badge/ORCID-0009--0005--4557--554X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-4557-554X)
  [![Google Scholar](https://img.shields.io/badge/Google%20Scholar-CMcrCYYAAAAJ-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=CMcrCYYAAAAJ)
  [![ResearchGate](https://img.shields.io/badge/ResearchGate-Fajar--Romadhan-00CCBB?logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Fajar-Romadhan)
  [![Kaggle](https://img.shields.io/badge/Kaggle-jareedhnnn-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/jareedhnnn)
  [![GitHub](https://img.shields.io/badge/GitHub-fajar--romadhan-181717?logo=github&logoColor=white)](https://github.com/fajar-romadhan)
- **Ari Muzakir** — Fakultas Sains dan Teknologi, Universitas Bina Darma, Palembang, Indonesia
- **Usman Ependi** — Program Pascasarjana, Universitas Bina Darma, Palembang, Indonesia
- **Andri** — Program Studi Sistem Informasi, Universitas Bina Darma, Palembang, Indonesia

---

## Lisensi

- **Kode & Notebook** (`notebooks/`): Menggunakan **MIT License**.
- **Dataset & Anotasi** (`dataset/`): Menggunakan **Creative Commons Attribution 4.0 International (CC BY 4.0)** — bebas digunakan untuk keperluan riset dan akademik dengan mencantumkan sitasi paper IEEE ICVEE 2026.

Lihat [`LICENSE`](LICENSE) untuk ketentuan lengkap.
