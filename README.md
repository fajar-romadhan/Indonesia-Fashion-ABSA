# Indonesia-Fashion-ABSA (ABSA-FMI)

[![IEEE Xplore](https://img.shields.io/badge/IEEE%20Xplore-10.1109%2FICVEE71133.2026.11766515-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11766515)
[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian)
[![Hugging Face Model](https://img.shields.io/badge/Hugging%20Face-Model%20Weights-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention)
[![Hugging Face Space](https://img.shields.io/badge/Hugging%20Face-Backend%20API-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://absa-lstm-project.vercel.app/)
[![HKI DJKI](https://img.shields.io/badge/HKI%20DJKI-001433941-2E7D32)](docs/ABSA-FMI_System_Manual_Book.pdf)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20CC%20BY%204.0-blue.svg)](LICENSE)

*Baca README ini dalam [Bahasa Indonesia](README.id.md).*

**Indonesia-Fashion-ABSA** (**ABSA-FMI**: *Aspect-Based Sentiment Analysis Fashion Marketplace Indonesia*) is an open research resource, annotated Indonesian e-commerce corpus, and deep learning pipeline for **multi-aspect sentiment understanding** on Indonesian fashion marketplace reviews.

The system jointly classifies sentiment across **six product aspects** using a **Multi-Output LSTM** with **Additive Attention** and **200-dimensional pre-trained Word2Vec** embeddings, trained with **focal loss**, **class-balanced weighting**, and **targeted synonym augmentation**:

1. **Quality** (*Kualitas*)
2. **Material** (*Bahan*)
3. **Size** (*Ukuran*)
4. **Design** (*Desain*)
5. **Color** (*Warna*)
6. **Comfort** (*Kenyamanan*)

Each aspect is classified into three classes: **`Positive`**, **`Negative`**, or **`Not Assessed`** (aspect absence—covering reviews that do not mention the aspect or mention it without evaluative content—rather than neutral sentiment).

---

## Research Paper & Citation

This repository accompanies our peer-reviewed paper published in the proceedings of **The 9th IEEE International Conference on Vocational Education and Electrical Engineering (ICVEE 2026)**:

> **Fajar Romadhan, Ari Muzakir, Usman Ependi, and Andri**, *"Attention-Enhanced Multi-Output LSTM for Multi-Aspect Sentiment Understanding in Indonesian Fashion Marketplace,"* in **2026 Ninth International Conference on Vocational Education and Electrical Engineering (ICVEE)**, Surabaya, Indonesia, Sept. 17–18, 2026, pp. 348–353, doi: [10.1109/ICVEE71133.2026.11766515](https://ieeexplore.ieee.org/document/11766515).

If you use the dataset, notebooks, or methodology in your research, please cite:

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

## Repository Structure

```text
Indonesia-Fashion-ABSA/
├── dataset/
│   ├── README.md                                # Dataset Card: schema, stats, annotation protocol & Kaggle mapping
│   ├── reviews_filtered.xlsx                    # 6,158 filtered Indonesian Shopee fashion reviews
│   ├── reviews_labeled.xlsx                     # 6,158 reviews labeled across 6 product aspects
│   ├── gold_standard_annotations.csv            # 349 human-annotated gold-standard reviews
│   └── inter_annotator_agreement.csv            # 53 adjudicated inter-annotator disagreement records
├── notebooks/
│   ├── 01_preprocessing_and_labeling.ipynb      # Text cleaning, topic validation, and lexicon labeling pipeline
│   └── 02_multi_output_lstm_attention.ipynb     # Multi-output LSTM + Additive Attention training & evaluation
├── docs/
│   └── ABSA-FMI_System_Manual_Book.pdf          # Complete technical manual & user guide (HKI registered)
├── CITATION.cff                                 # Machine-readable citation metadata for GitHub
├── LICENSE                                      # MIT (code/notebooks) & CC BY 4.0 (dataset)
├── README.md                                    # English documentation
└── README.id.md                                 # Indonesian documentation
```

For full column schemas, aspect-level label distributions, and the filename mapping to our [Kaggle Dataset mirror](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian), see [`dataset/README.md`](dataset/README.md).

---

## Dataset Overview & Label Reliability

- **Corpus Filtering**: Collected **20,209** raw Shopee fashion reviews across five categories (*t-shirts, trousers, hoodies, shirts, shoes*) and filtered down to **6,158** unique, valid reviews (**3,633** structured template reviews + **2,525** free-text reviews; median length **10 tokens**).
- **Aspect-Sentiment Pairs**: Labeling 6,158 reviews across 6 aspects yields **36,948** aspect-sentiment pairs:
  - **Not Assessed**: `25,879` (`70.0%`)
  - **Positive**: `10,141` (`27.4%`)
  - **Negative**: `928` (`2.51%`)
- **Human Gold-Standard Audit**: Two annotators independently annotated **349** reviews across all 6 aspects (`2,094` decisions), achieving **Cohen's $\kappa = 0.624$** overall (**$\kappa = 0.911$** on sentiment polarity given aspect presence; **$\kappa = 0.391$** on aspect presence). Against the adjudicated gold standard, the rule-based labeler reproduced **86.4%** of human decisions (`1,809 / 2,094`).
- **Data Splitting & Augmentation**: Multilabel stratified 60/20/20 split into **3,694** train (`4,133` after Word2Vec synonym-replacement augmentation on negative instances), **1,232** validation, and **1,232** held-out test reviews.

---

## Benchmark Results

### 1. Staged Ablation Study (Test Set, $N = 1,232$)

| Configuration | Accuracy | Macro-F1 | Weighted F1 | Negative F1 |
|---|---:|---:|---:|---:|
| Trivial baseline (majority class) | – | 0.2734 | 0.5811 | 0.0000 |
| A. Random embedding (100d) + single LSTM | 0.8891 | 0.6819 | 0.8866 | 0.3653 |
| B. + Pre-trained Word2Vec (200d) | 0.9192 | 0.7333 | 0.9191 | 0.4057 |
| C. + Stacked LSTM, Additive Attention, Focal Loss, CB, EMA | 0.9209 | 0.7536 | 0.9224 | 0.4553 |
| **D. + Per-aspect threshold tuning (Final)** | **0.9298** | **0.7568** | **0.9286** | **0.4441** |

### 2. Per-Aspect Performance (Final Model, Test Set $N = 1,232$)

| Aspect | Accuracy | Macro-F1 | Weighted F1 | Negative F1 | AUC (Pos) | AUC (Neg) | PR-AUC (Neg) | Lift |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Quality | 0.9196 | 0.7184 | 0.9180 | 0.3750 | 0.9683 | 0.7783 | 0.2905 | 9.9× |
| Material | 0.9334 | 0.8277 | 0.9322 | **0.6207** | 0.9717 | 0.9106 | **0.6337** | 22.3× |
| Size | 0.9286 | 0.7203 | 0.9297 | 0.4364 | 0.9356 | 0.8772 | 0.4889 | 11.0× |
| Design | 0.9075 | 0.7453 | 0.9045 | 0.4444 | 0.9562 | 0.8178 | 0.3569 | **36.6×** |
| Color | **0.9554** | **0.8249** | **0.9553** | 0.5484 | **0.9830** | **0.9383** | 0.5830 | 23.2× |
| Comfort | 0.9343 | 0.7044 | 0.9321 | 0.2400 | 0.9681 | 0.7379 | 0.1902 | 14.6× |
| **Mean** | **0.9298** | **0.7568** | **0.9286** | **0.4441** | **0.9638** | **0.8433** | **0.4239** | **19.6×** |

---

## Live Demo, API & Documentation

- **Web Application (Vercel)**: [https://absa-lstm-project.vercel.app/](https://absa-lstm-project.vercel.app/)
- **Pre-trained Model Weights (Hugging Face Model)**: [https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention](https://huggingface.co/fajarromadhan/absa-fmi-lstm-attention)
- **Backend Inference Space (Hugging Face)**: [https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend](https://huggingface.co/spaces/fajarromadhan/absa-lstm-backend)
- **Interactive API Docs (Swagger)**: [https://fajarromadhan-absa-lstm-backend.hf.space/docs](https://fajarromadhan-absa-lstm-backend.hf.space/docs)
- **Kaggle Dataset Mirror**: [https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian)
- **Technical Manual & User Guide**: [`docs/ABSA-FMI_System_Manual_Book.pdf`](docs/ABSA-FMI_System_Manual_Book.pdf)

---

## Limitations & Future Work

1. **Rule-Derived Training Reference**: Training labels agree with human judgment in `86.4%` of decisions; reported metrics reflect agreement against a validated but imperfect reference rather than exhaustive human annotation.
2. **Bundled Optimization Ablation**: Configuration C introduces stacked LSTM, additive attention, focal loss, class-balanced weighting, and EMA together; isolating the individual contribution of attention remains future work.
3. **Transformer Baselines**: Benchmarking against Indonesian pre-trained transformers such as **IndoBERT** is a high-priority next step.
4. **Statistical Significance & Generalization**: Evaluation uses a single stratified split; multi-seed/cross-validation runs and cross-platform testing remain open.

---

## Intellectual Property Rights

The **ABSA-FMI** system manual and technical documentation are officially registered with the **Directorate General of Intellectual Property (DJKI)**, Ministry of Law and Human Rights of the Republic of Indonesia:

- **Title**: *Manual Book Sistem ABSA-FMI (Aspect-Based Sentiment Analysis Fashion Marketplace Indonesia)*
- **Registration Number**: `001433941`
- **Application Number**: `EC002026151383`
- **Registration Date**: August 21, 2026
- **Authors**: Fajar Romadhan, Ari Muzakir, Usman Ependi
- **Copyright Holder**: Fajar Romadhan

---

## Authors & Academic Profiles

- **Fajar Romadhan** — Department of Information Systems, Universitas Bina Darma, Palembang, Indonesia  
  [![ORCID](https://img.shields.io/badge/ORCID-0009--0005--4557--554X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-4557-554X)
  [![Google Scholar](https://img.shields.io/badge/Google%20Scholar-CMcrCYYAAAAJ-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=CMcrCYYAAAAJ)
  [![ResearchGate](https://img.shields.io/badge/ResearchGate-Fajar--Romadhan-00CCBB?logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Fajar-Romadhan)
  [![Kaggle](https://img.shields.io/badge/Kaggle-jareedhnnn-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/jareedhnnn)
  [![GitHub](https://img.shields.io/badge/GitHub-fajar--romadhan-181717?logo=github&logoColor=white)](https://github.com/fajar-romadhan)
- **Ari Muzakir** — Faculty of Science and Technology, Universitas Bina Darma, Palembang, Indonesia
- **Usman Ependi** — Postgraduate Program, Universitas Bina Darma, Palembang, Indonesia
- **Andri** — Department of Information Systems, Universitas Bina Darma, Palembang, Indonesia

---

## License

- **Code & Notebooks** (`notebooks/`): Released under the **MIT License**.
- **Datasets & Annotations** (`dataset/`): Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — free to use for academic and research purposes with proper citation to the IEEE ICVEE 2026 paper.

See [`LICENSE`](LICENSE) for full details.
