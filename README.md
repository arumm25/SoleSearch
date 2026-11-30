# 👟 SoleSearch

**A shoe search engine that compares BM25 with hybrid retrieval (BM25 + dense).**
Type what you want, narrow it down with Boolean filters, or search by photo.

*Preprocessing · Boolean Retrieval · BM25 · Dense Retrieval · Hybrid Fusion · IR Evaluation*

![status](https://img.shields.io/badge/status-in%20development-orange)
![python](https://img.shields.io/badge/python-3.10%2B-blue)
![license](https://img.shields.io/badge/license-MIT-green)

> 🇮🇩 **Ringkasan:** SoleSearch adalah sistem pencarian sepatu yang menguji apakah gabungan pencarian kata (BM25) dan pencarian makna (dense retrieval) menghasilkan peringkat yang lebih relevan daripada BM25 saja, pada 9.219 produk sepatu. Ada juga filter Boolean dan pencarian dengan foto. Hasilnya diukur dengan P@k, MAP, nDCG, dan MRR. Dibuat untuk mata kuliah **Sistem Temu Kembali Informasi (STKI)**, Universitas Dian Nuswantoro.

---

## ✨ What is SoleSearch?

A shopper types *"sepatu lari hitam pria"*, but the product page says *"Sports Shoes, cushioned footbed"*. Plain keyword search struggles with this. Semantic search handles the meaning but can miss words that must match exactly, such as brand names and shoe types.

SoleSearch puts the two approaches side by side on the same catalogue of 9,219 shoes:

- **BM25** (baseline): matches the words themselves.
- **Hybrid** (proposed): combines BM25 with dense retrieval, using a weighted sum or Reciprocal Rank Fusion (RRF).

Sweeping the weight α from 0 to 1 also covers dense-only (α = 0) and BM25-only (α = 1), so no separate runs are needed.

### Features

| | Feature | Technique | Priority |
|---|---|---|---|
| F1 | Hybrid text search | BM25 + dense retrieval (sentence-transformers, FAISS), fused by α or RRF | Main (research focus) |
| F2 | Search by photo | Image embeddings (CLIP) + FAISS | Bonus, not part of the evaluation |
| F3 | Boolean filter | Inverted index with AND / OR / NOT | Supporting |

### Research questions

1. **RQ1:** Does hybrid BM25 + dense give higher nDCG@10 and MAP than BM25 alone or dense alone?
2. **RQ2:** How do the value of α and the fusion method (weighted or RRF) affect the ranking?
3. **RQ3:** How does it perform on keyword queries, descriptive sentences, and Indonesian queries?

## 🧠 How it works

**System flow** (offline indexing, online search, evaluation):

![System flow](docs/alur_sistem.png)

**Research flow** (problem, objective, method, algorithm, design, evaluation, output):

![Research flow](docs/alur_penelitian.png)

In short:

- **Offline:** each shoe becomes one document (name, brand, attributes, cleaned description). Documents are preprocessed and indexed three ways: an inverted index (Boolean), BM25 statistics, and sentence embeddings in FAISS.
- **Online:** the query goes through the same preprocessing, is scored by BM25 and by dense retrieval, the two scores are fused, and an optional Boolean filter narrows the list.
- **Evaluation:** a fixed set of queries is run through every method and scored against relevance labels derived from product attributes.

## 📚 Course concepts covered (STKI)

| Meeting | Course topic | Where it appears in SoleSearch |
|---|---|---|
| P2 | Document preprocessing (case folding, tokenization, stopwords, stemming) | Preprocessing for documents and queries |
| P3 | Boolean retrieval, inverted index, posting-list merge | Boolean filter (F3), written from scratch |
| P4 | Vector Space Model, TF-IDF, cosine similarity; dense retrieval | Dense retrieval with sentence-transformers + FAISS |
| P5 | TF-IDF vs BM25 (k1, b); hybrid α·BM25 + (1−α)·dense | BM25 written from scratch; weighted fusion |
| P6 | Search engine architecture; vector databases; RRF | Offline/online design, FAISS index, RRF (k = 60) |
| P7 | P@k, MAP, nDCG, MRR; BEIR | Evaluation experiments E1 to E5 |

TF-IDF is not a main model here, because BM25 is its improvement. It stays in the picture as the starting point that BM25 builds on.

## 🗂️ Dataset

**Fashion Product Images Dataset** by Param Aggarwal ([Kaggle](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-dataset)), originally collected from Myntra's catalogue. License: MIT (as shown on the Kaggle page).

Only the **Footwear** category is used: 9,219 of 44,424 products.

| Type | Count | Type | Count |
|---|---|---|---|
| Casual Shoes | 2,845 | Sandals | 897 |
| Sports Shoes | 2,036 | Formal Shoes | 637 |
| Heels | 1,323 | Flats | 500 |
| Flip Flops | 914 | Sports Sandals | 67 |

- Fields indexed: product name, brand, description, and article attributes. Cleaned descriptions average about 139 words per document.
- Used for relevance labels and filters: `articleType`, `baseColour`, `gender`.
- Also kept: `usage`, `season`, `price`, `rating`, and a 224 px thumbnail (for F2).
- The catalogue is in English, so the English stopword list and the Snowball stemmer are used.
- The dataset is used for academic, non-commercial purposes and is **not redistributed** in this repository. Download it from Kaggle.

Known data issues: product types are imbalanced (Sports Sandals only 67), so queries are spread evenly across types and results are reported per type. Duplicates and missing values (`baseColour`, `usage`, description) are checked during EDA.

## 🔧 Design choices

- **No model training.** Sentence embeddings come from pre-trained models; only parameters (α, k1, b) are tuned.
- **Dense models:** two candidates, an English one (`all-MiniLM-L6-v2`) and a multilingual one for Indonesian queries. The multilingual model is chosen during implementation.
- **Score fusion:** BM25 and dense scores are min-max normalised before the weighted sum α·BM25 + (1−α)·dense. RRF uses k = 60.
- **Indonesian queries:** stopwords and stemming for Indonesian are applied to the query. BM25 is expected to be weak here because the catalogue is English, which is exactly where dense retrieval should help (RQ3).
- **Tuning without peeking:** about one third of the queries are used to tune α, k1 and b; the rest are kept for the final test.
- **Search ranges:** k1 ∈ {0.9 … 2.0}, b ∈ {0.5 … 0.9}, α from 0 to 1 in steps of 0.1, RRF k = 60.

### How relevance is judged

Hand-labelling thousands of results is not practical, so relevance comes from product attributes. For each query the target is a shoe type, a colour and a gender:

- **2** if type, colour and gender all match,
- **1** if two of the three match,
- **0** otherwise.

Product names already contain colour and type, so these labels can favour BM25. To check this, the index is also tested with different contents (see E3), and queries are written with different words from the product names.

## 🧪 Experiments

About **60 queries**: 20 keyword, 20 descriptive sentences, 20 in Indonesian, spread evenly across shoe types.

| ID | Experiment | Answers |
|---|---|---|
| E1 | BM25 vs the best hybrid | RQ1 |
| E2 | Sweep α from 0 to 1; weighted fusion vs RRF (main experiment) | RQ2 |
| E3 | Index contents: name only; name + attributes; name + attributes + description; description without name | RQ1, label leakage |
| E4 | Results split by query type | RQ3 |
| E5 | Time per query and index size | Practicality |

**Metrics:** Precision@5, Precision@10, MAP, **nDCG@10** (main, graded relevance 0 to 2), MRR, and time per query.

**Success criterion:** hybrid counts as better if its nDCG@10 is at least 0.03 higher than the best of BM25-only and dense-only, on at least two of the three query types, and the difference is significant (paired bootstrap or Wilcoxon, p < 0.05). The 0.03 threshold is a proposal and can be adjusted. If hybrid is not better, the result is still reported and analysed.

## 🚧 Roadmap

- [x] Dataset selection and exploration
- [x] Shoe corpus (text cleaning and thumbnails)
- [ ] **Week 1:** preprocessing, inverted index (Boolean), BM25 from scratch
- [ ] **Week 2:** dense retrieval (FAISS), hybrid fusion, test queries, automatic relevance labels
- [ ] **Week 3:** experiments E1 to E5 and validation
- [ ] **Week 4:** web app, deployment, final report

## 📈 Results

*Tables will be added here when the experiments are finished.*

| Method | P@5 | P@10 | MAP | nDCG@10 | MRR | Time/query |
|---|---|---|---|---|---|---|
| BM25 (α = 1) | – | – | – | – | – | – |
| Dense only (α = 0) | – | – | – | – | – | – |
| Hybrid (best α) | – | – | – | – | – | – |
| Hybrid (RRF) | – | – | – | – | – | – |

Boolean retrieval is an attribute filter and returns an unranked set, so it is not part of this comparison.

## 📁 Project structure

```
SoleSearch/
├── data/                  # shoes_corpus.csv (not committed, see Dataset)
├── docs/                  # flowcharts used in this README
├── src/
│   ├── preprocessing.py   # cleaning, tokenization, stopwords, stemming
│   ├── boolean_index.py   # inverted index + AND / OR / NOT
│   └── bm25.py            # BM25 from scratch
├── run_stage1.py          # demo: preprocessing, Boolean search, BM25
├── requirements.txt
└── README.md
```

Planned: `src/dense.py`, `src/hybrid.py`, `src/evaluation.py`, `notebooks/`, `app/`, `reports/`. The structure fills in as each stage is completed.

## ▶️ Quick start (stage 1)

```bash
pip install -r requirements.txt
# put shoes_corpus.csv in data/  (built from the Kaggle dataset)
python run_stage1.py
```

The script prints vocabulary size before and after preprocessing, three Boolean queries, and the top five BM25 results for two sample queries.

## 🛠️ Tech stack

Python · pandas · NumPy · NLTK · scikit-learn · sentence-transformers · FAISS · CLIP · Streamlit/Gradio

## 🙏 Acknowledgements

- Dataset: Param Aggarwal, *Fashion Product Images Dataset* (Kaggle), data originally from Myntra.
- Course: Sistem Temu Kembali Informasi (STKI) 2026, Universitas Dian Nuswantoro.
- Methods: Cormack, Clarke & Büttcher (2009) for Reciprocal Rank Fusion; Thakur et al. (2021) for BEIR.

## 📄 License

Code is released under the [MIT License](LICENSE). The dataset is subject to its own terms.
