# Dataset Card: Indonesia-Fashion-ABSA

This directory contains the curated Indonesian fashion e-commerce review corpus, rule-labeled ABSA dataset, human-annotated gold standard, and inter-annotator adjudication logs accompanying:

> **Attention-Enhanced Multi-Output LSTM for Multi-Aspect Sentiment Understanding in Indonesian Fashion Marketplace**  
> *2026 Ninth International Conference on Vocational Education and Electrical Engineering (ICVEE)*, pp. 348–353  
> DOI: [10.1109/ICVEE71133.2026.11766515](https://ieeexplore.ieee.org/document/11766515)

---

## Files & Kaggle Mirror Mapping

| GitHub File (`dataset/`) | Kaggle Mirror Filename | Records | Description |
|---|---|---:|---|
| `reviews_filtered.xlsx` | `dataset_filtered.xlsx` | 6,158 | Deduplicated and length-filtered Shopee Indonesian fashion reviews across 5 categories (*t-shirts, trousers, hoodies, shirts, shoes*). |
| `reviews_labeled.xlsx` | `dataset_labeled_v6.xlsx` | 6,158 | Reviews labeled across 6 product aspects (`Quality`, `Material`, `Size`, `Design`, `Color`, `Comfort`) with 3 classes (`Positive`, `Negative`, `Not Assessed`). |
| `gold_standard_annotations.csv` | `gold_anotasi_manual.csv` | 349 | Human-annotated gold-standard evaluation subset independently labeled by two annotators and adjudicated. |
| `inter_annotator_agreement.csv` | – | 53 | Adjudicated disagreement records used to compute inter-annotator reliability (Cohen's $\kappa$). |

> **Kaggle Dataset Mirror**: [https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian](https://www.kaggle.com/datasets/jareedhnnn/shopee-fashion-reviews-indonesian) (also includes the unfiltered `DATASET_dengan_Kategori (1).xlsx` with all 20,209 raw reviews).

---

## Aspect & Class Definition

Each review is evaluated across **6 product aspects**:
1. **Quality** (*Kualitas*)
2. **Material** (*Bahan*)
3. **Size** (*Ukuran*)
4. **Design** (*Desain*)
5. **Color** (*Warna*)
6. **Comfort** (*Kenyamanan*)

Each aspect takes one of three classes:
- **Positive**
- **Negative**
- **Not Assessed** — aspect is either not mentioned or mentioned without evaluative content (not treated as neutral sentiment).

### Corpus Label Distribution (`6,158` reviews × `6` aspects = `36,948` pairs)

| Class | Count | Share |
|---|---:|---:|
| Not Assessed | 25,879 | 70.0% |
| Positive | 10,141 | 27.4% |
| Negative | 928 | 2.51% |

---

## CSV Schemas

### `gold_standard_annotations.csv` (349 rows)
`row_id`, `urut`, `rating`, `ulasan`, `gold_kualitas`, `gold_bahan`, `gold_ukuran`, `gold_desain`, `gold_warna`, `gold_kenyamanan`, `anotator`, `ragu`, `ada_perbedaan`, `sudah_dinilai`

### `inter_annotator_agreement.csv` (53 rows)
`row_id`, `ulasan`, `aspek`, `label_1`, `label_2`, `keputusan_final`

---

## Annotation Reliability

- **Human Gold Standard**: 349 reviews (`2,094` aspect decisions) annotated by two independent annotators with adjudication.
- **Inter-Annotator Agreement**: Overall Cohen's $\kappa = 0.624$; polarity agreement given aspect presence $\kappa = 0.911$; aspect presence agreement $\kappa = 0.391$.
- **Automated Labeler Agreement**: The lexicon-based labeling pipeline reproduces **86.4%** (`1,809 / 2,094`) of adjudicated human decisions.

---

## Citation & License

This dataset is released under **CC BY 4.0**. Please cite the IEEE ICVEE 2026 paper when using this resource (see root [`CITATION.cff`](../CITATION.cff) or [`README.md`](../README.md)).
