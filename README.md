# 👟 SoleSearch

**A Hybrid Information Retrieval System for Footwear Product Discovery**

SoleSearch is an Information Retrieval (IR) project designed to help users discover footwear products through text-based search, Boolean filtering, and semantic retrieval.

The project investigates whether combining lexical retrieval (BM25) and dense retrieval can produce more relevant search results than using a single retrieval method.

Developed as a project for the **Information Retrieval System (STKI)** course at Universitas Dian Nuswantoro.

---

## 🎯 Project Overview

SoleSearch aims to develop a footwear search engine that supports:

- **Boolean Retrieval:** Filter products using specific attributes and conditions.
- **BM25 Retrieval:** Rank products based on lexical relevance.
- **Dense Retrieval:** Retrieve products based on semantic similarity using text embeddings.
- **Hybrid Retrieval:** Combine BM25 and dense retrieval to improve search relevance.
- **Image Retrieval (Additional Feature):** Explore image-based product search using CLIP.

The main research focus is evaluating the effectiveness of hybrid lexical-dense retrieval compared with individual retrieval methods.

---

## 📊 Dataset

**Dataset:** [Fashion Product Images (Small) – Kaggle](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-small)

| Description | Quantity |
|---|---:|
| Original fashion products | 44,446 |
| Filtered footwear products | 9,222 |
| Unique product IDs | 9,222 |
| Missing product IDs | 0 |
| Missing image references | 0 |

The footwear corpus contains product metadata, including:

- Gender
- Product category
- Article type
- Base colour
- Season
- Year
- Usage
- Product display name
- Text document
- Image filename

The original dataset is retained separately and is not included in this repository.

---

## ⚙️ Retrieval Architecture

The planned retrieval pipeline consists of two main stages.

### Offline Processing

1. Dataset preparation and footwear filtering.
2. Text preprocessing and document construction.
3. Boolean inverted index construction.
4. BM25 index preparation.
5. Text embedding generation.
6. FAISS vector index construction.
7. CLIP image embedding preparation (additional feature).

### Online Retrieval

1. User submits a text query.
2. Query preprocessing.
3. Boolean filtering when required.
4. BM25 retrieval.
5. Dense retrieval.
6. Hybrid score fusion.
7. Ranked product results.

Image-based retrieval will be developed as an additional capability.

---

## 📈 Evaluation

The retrieval system will be evaluated using:

- Precision@K (P@K)
- Mean Average Precision (MAP)
- Normalized Discounted Cumulative Gain (nDCG)
- Mean Reciprocal Rank (MRR)

The evaluation will compare different retrieval configurations using a manually assessed relevance dataset.

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Data processing | Pandas, NumPy |
| Text preprocessing | NLTK / Python NLP libraries |
| Lexical retrieval | BM25 |
| Dense retrieval | Sentence Transformers |
| Vector search | FAISS |
| Image retrieval | CLIP |
| Application interface | Streamlit |
| Development environment | Kaggle Notebooks |
| Version control | GitHub |

---

## 📁 Repository Structure

```text
SoleSearch/
│
├── notebooks/
│   └── 01_dataset_preparation.ipynb
│
├── data/
│   └── processed/
│       └── notebook_01_manifest.json
│
├── README.md
├── LICENSE
└── .gitignore
```

Additional notebooks, source code, and application components will be added as development progresses.

---

## 🚧 Development Roadmap

| Stage | Development | Status |
|---|---|---|
| 01 | Dataset Preparation & Corpus Construction | Completed |
| 02 | Text Preprocessing & Boolean Retrieval | Planned |
| 03 | BM25 Retrieval | Planned |
| 04 | Dense Retrieval & FAISS | Planned |
| 05 | Hybrid Retrieval & Score Fusion | Planned |
| 06 | Retrieval Evaluation | Planned |
| 07 | CLIP Image Retrieval | Additional Feature |
| 08 | Streamlit Application & Deployment | Planned |

---

## 📌 Current Development Status

**Current milestone: Notebook 01 – Dataset Preparation**

The footwear dataset has been successfully filtered and validated, producing a corpus of 9,222 footwear products.

The next development milestone focuses on implementing the core text-based Information Retrieval pipeline.

---

## 📄 License

This repository uses the MIT License for its original code.

The Fashion Product Images dataset remains subject to its original source licensing and usage conditions. Please refer to the original Kaggle dataset documentation.

---

**Project:** SoleSearch  
**Course:** Sistem Temu Kembali Informasi (STKI)  
**Status:** In Development
