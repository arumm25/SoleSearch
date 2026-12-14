# 👟 SoleSearch

**A Hybrid Information Retrieval System for Footwear Product Discovery**

SoleSearch is a hybrid Information Retrieval (IR) system designed to help users discover footwear products through text-based search, Boolean queries, and semantic retrieval.

The project combines **lexical retrieval (BM25)** and **dense retrieval (text embeddings)** to investigate whether integrating keyword-based and semantic search can improve retrieval effectiveness compared to individual retrieval methods.

SoleSearch is developed as an academic product for the **Sistem Temu Kembali Informasi (STKI)** course at Universitas Dian Nuswantoro.

---

## 🎯 1. Project Overview

SoleSearch aims to provide an interactive footwear search engine that allows users to find products based on their search queries and product attributes.

The system focuses on five main capabilities:

- **Boolean Retrieval:** Retrieve relevant documents using Boolean operators such as AND, OR, and NOT through an inverted index.
- **BM25 Retrieval:** Rank documents based on lexical relevance using the BM25 probabilistic ranking function.
- **Dense Retrieval:** Retrieve semantically relevant products using text embeddings and vector similarity.
- **Hybrid Retrieval:** Combine lexical and semantic retrieval results through a score or rank fusion strategy.
- **Image Retrieval (Additional Feature):** Explore image-based footwear search using CLIP embeddings.

### Research Focus

The primary research objective is to evaluate whether hybrid lexical-dense retrieval provides better search effectiveness than standalone BM25 and dense retrieval.

The project also explores how Boolean filtering can improve the precision and relevance of product discovery.

---

## 📊 2. Dataset

**Dataset:** [Fashion Product Images (Small) – Kaggle](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-small)

The original dataset contains 44,446 fashion products. For SoleSearch, the dataset is filtered to include footwear products only.

### Dataset Summary

| Description | Quantity |
|---|---:|
| Original fashion products | 44,446 |
| Filtered footwear products | 9,222 |
| Unique product IDs | 9,222 |
| Duplicate product IDs | 0 |
| Missing product IDs | 0 |
| Available footwear images | 9,222 |
| Missing footwear images | 0 |

### Corpus Attributes

The processed footwear corpus contains 12 columns:

| Attribute | Description |
|---|---|
| id | Unique product identifier |
| gender | Target gender |
| masterCategory | Main product category |
| subCategory | Product subcategory |
| articleType | Specific footwear type |
| baseColour | Product base colour |
| season | Product season |
| year | Product release year |
| usage | Product usage classification |
| productDisplayName | Product name |
| document_raw | Constructed searchable text document |
| image_filename | Corresponding image filename |

The original dataset is not included in this repository. It can be obtained from the original Kaggle source.

---

## ⚙️ 3. System Architecture

SoleSearch uses two primary processing stages: offline indexing and online retrieval.

### 3.1 Offline Processing

The offline pipeline prepares product documents and retrieval indexes before users perform searches.

1. **Dataset Preparation:** Filter footwear products and validate metadata and image references.
2. **Text Document Construction:** Combine product names and metadata into searchable text documents.
3. **Text Preprocessing:** Apply normalization, tokenization, stopword handling, and other relevant preprocessing operations.
4. **Inverted Index Construction:** Build an inverted index to support Boolean Retrieval.
5. **BM25 Indexing:** Calculate document statistics and prepare BM25 retrieval components.
6. **Dense Embedding Generation:** Convert product documents into dense vector representations.
7. **FAISS Index Construction:** Store and retrieve dense vectors efficiently.
8. **Image Embedding Preparation:** Generate image embeddings using CLIP as an additional retrieval capability.

### 3.2 Online Retrieval

The online pipeline processes user queries and returns ranked footwear products.

1. User submits a text query.
2. Query preprocessing is performed.
3. Boolean operators and attribute filters are interpreted when provided.
4. BM25 retrieves and ranks lexically relevant documents.
5. Dense retrieval finds semantically similar documents.
6. Hybrid fusion combines retrieval results.
7. Products are ranked and displayed in the application.

Image-based retrieval will be provided as an additional search option.

### 3.3 Hybrid Retrieval Strategy

The main retrieval approach combines two complementary methods:

| Retrieval Method | Main Function |
|---|---|
| BM25 | Measures lexical relevance between query terms and product documents |
| Dense Retrieval | Measures semantic similarity using text embeddings |
| Hybrid Retrieval | Combines lexical and semantic retrieval signals |

The project will investigate score fusion and/or rank fusion strategies, including weighted score fusion and Reciprocal Rank Fusion (RRF).

The final fusion strategy will be determined through comparative experiments.

---

## 📈 4. Evaluation Methodology

The effectiveness of SoleSearch will be evaluated using a manually constructed query set and relevance judgments.

The planned evaluation dataset consists of approximately 60 search queries covering different footwear types, attributes, and search intentions.

### Evaluation Metrics

| Metric | Purpose |
|---|---|
| Precision@K (P@K) | Measures the proportion of relevant results in the top K |
| Mean Average Precision (MAP) | Measures ranking effectiveness across multiple queries |
| Normalized Discounted Cumulative Gain (nDCG) | Measures ranking quality while considering relevance levels |
| Mean Reciprocal Rank (MRR) | Measures how highly the first relevant result appears |

### Comparative Experiments

The evaluation will compare several retrieval configurations:

- **E1:** Boolean Retrieval.
- **E2:** BM25 Retrieval.
- **E3:** Dense Retrieval.
- **E4:** Hybrid Retrieval using score fusion.
- **E5:** Hybrid Retrieval using rank fusion (RRF).

The results will be analyzed to identify the most effective retrieval configuration.

Image retrieval using CLIP will be evaluated separately if implemented within the project scope.

---

## 🛠️ 5. Technology Stack

The following technologies are planned for system development.

| Component | Technology |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Text Preprocessing | NLTK / Python NLP Libraries |
| Boolean Retrieval | Inverted Index |
| Lexical Retrieval | BM25 |
| Dense Retrieval | Sentence Transformers |
| Vector Search | FAISS |
| Similarity Calculation | Cosine Similarity |
| Hybrid Fusion | Weighted Score Fusion / RRF |
| Image Retrieval | CLIP |
| Application Interface | Streamlit |
| Development Environment | Kaggle Notebooks |
| Version Control | Git and GitHub |
| Deployment | Streamlit Community Cloud |

---

## 📁 6. Repository Structure

The repository is organized to separate notebooks, application source code, and processed data artifacts.

```text
SoleSearch/
│
├── notebooks/
│   ├── 01_dataset_preparation.ipynb
│   ├── 02_text_preprocessing_boolean_bm25.ipynb
│   ├── 03_dense_retrieval.ipynb
│   ├── 04_hybrid_retrieval.ipynb
│   └── 05_evaluation.ipynb
│
├── data/
│   └── processed/
│       ├── shoes_corpus.csv
│       └── notebook_01_manifest.json
│
├── app/
│   └── streamlit_app.py
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

**Note:** The structure above represents the planned repository organization. Files will be added as their respective development stages are completed. The original dataset and large image collection will not be committed to the repository.

---

## 🚧 7. Development Roadmap

| Stage | Development Activity | Status |
|---|---|---|
| 01 | Dataset Preparation & Corpus Construction | Completed |
| 02 | Text Preprocessing & Boolean Retrieval | Planned |
| 03 | BM25 Retrieval Implementation | Planned |
| 04 | Dense Retrieval & FAISS | Planned |
| 05 | Hybrid Retrieval & Score Fusion | Planned |
| 06 | Retrieval Evaluation & Comparative Experiments | Planned |
| 07 | CLIP-Based Image Retrieval | Additional Feature |
| 08 | Streamlit Application Development | Planned |
| 09 | Deployment & Final Documentation | Planned |

---

## 📌 8. Current Development Status

**Current Milestone: Notebook 01 – Dataset Preparation & Corpus Construction**

The first development stage has been completed successfully.

Key achievements:

- Connected the original Fashion Product Images dataset through Kaggle.
- Identified and filtered 9,222 footwear products.
- Validated product identifiers and dataset quality.
- Verified the availability of all 9,222 footwear images.
- Constructed searchable text documents from product metadata.
- Generated the final footwear corpus containing 12 columns.
- Exported the processed corpus and generated a dataset manifest.
- Performed final integrity verification.

The next milestone is **Notebook 02 – Text Preprocessing, Boolean Retrieval, and BM25**, which will establish the core lexical retrieval functionality of SoleSearch.

---

## 📚 9. References

1. [Fashion Product Images (Small) – Kaggle Dataset](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-small)
2. Robertson, S., & Zaragoza, H. (2009). The Probabilistic Relevance Framework: BM25 and Beyond. *Foundations and Trends in Information Retrieval*.
3. [Sentence Transformers Documentation](https://www.sbert.net/)
4. [FAISS Documentation](https://faiss.ai/)
5. [CLIP – OpenAI](https://github.com/openai/CLIP)
6. [Streamlit Documentation](https://docs.streamlit.io/)

---

## 📄 10. License

This repository's original source code is distributed under the MIT License.

The Fashion Product Images dataset remains subject to its original licensing and usage conditions. Please refer to the original Kaggle dataset documentation before redistribution or commercial use.

---

**Project:** SoleSearch  
**Course:** Sistem Temu Kembali Informasi (STKI)  
**Institution:** Universitas Dian Nuswantoro  
**Development Status:** In Development
