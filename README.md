# GBM-RAG: Retrieval-Augmented Generation over Glioblastoma Literature

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![Cohere](https://img.shields.io/badge/Cohere-Embed%20v3%20%7C%20Rerank%20v3%20%7C%20Command%20R%2B-coral)](https://cohere.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A production-pattern RAG pipeline applied to glioblastoma (GBM) research literature. Built to demonstrate the full retrieval-augmented generation stack using Cohere's embedding, reranking, and generation APIs.

---

## What It Does

Glioblastoma multiforme is the most aggressive primary brain tumour (~15 month median survival). The PubMed literature on GBM spans thousands of abstracts covering molecular targets, treatment protocols, and genomic drivers. This pipeline makes that corpus queryable with grounded, citation-backed answers.

**Pipeline:**

```
PubMed E-utilities (MeSH query)
        │
        ▼
Abstract corpus  {pmid, title, abstract, year}
        │
        ▼  cohere.embed  (embed-english-v3.0, input_type=search_document)
FAISS IndexFlatIP  ◄── L2-normalised float32 vectors
        │
Query ──┤
        ▼  cohere.embed  (input_type=search_query)
Top-K candidates (cosine similarity)
        │
        ▼  cohere.rerank  (rerank-english-v3.0)
Top-N reranked passages
        │
        ▼  cohere.chat  (command-r-plus, documents=reranked passages)
Grounded answer + citations
```

---

## Key Design Decisions

**Asymmetric embedding types.** `embed-english-v3.0` was trained with separate tasks for documents and queries. Using `input_type=search_document` for the corpus and `input_type=search_query` at retrieval time is not cosmetic — mismatching them measurably degrades recall.

**Two-stage retrieval.** FAISS bi-encoder retrieval is fast but noisy. Cohere Rerank runs a cross-encoder over the top-K FAISS candidates, giving near-cross-encoder precision at bi-encoder speed. The ablation section in the notebook quantifies the difference.

**Grounded generation.** Passing reranked passages via the `documents=` parameter in `cohere.chat` activates Command R+'s citation mechanism — the model is instructed to restrict answers to retrieved context and return structured source attributions.

---

## Project Structure

```
gbm-rag/
├── notebooks/
│   └── GBM_RAG_Cohere.ipynb     # Full pipeline — start here
├── data/                         # Fetched corpus saved here (gitignored)
├── outputs/                      # FAISS index, embeddings (gitignored)
├── .env.example                  # Copy to .env and add your API key
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Quickstart

### 1. Clone and install

```bash
git clone https://github.com/NaMEleSs0616/gbm-rag.git
cd gbm-rag
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Set your Cohere API key

```bash
cp .env.example .env
# Edit .env and add your key:
# COHERE_API_KEY=your_key_here
```

Get a free API key at [cohere.com](https://cohere.com) — the free tier is sufficient to run this pipeline.

### 3. Run the notebook

```bash
jupyter notebook notebooks/GBM_RAG_Cohere.ipynb
```

Run cells top to bottom. Section 3 fetches ~200 abstracts from PubMed (free, no key needed). Sections 4–7 require your Cohere API key.

---

## Notebook Sections

| Section | Content |
|---|---|
| 1 | Install dependencies |
| 2 | Configuration — API key, model versions |
| 3 | PubMed E-utilities ingestion (MeSH-filtered GBM corpus) |
| 4 | Cohere Embed v3 — corpus embedding with correct input types |
| 5 | FAISS index construction and persistence |
| 6 | Two-stage retrieval: FAISS → Cohere Rerank |
| 7 | Grounded generation with Command R+ and citation attribution |
| 8 | Retrieval evaluation: Recall@k and MRR harness |
| 9 | Ablation: FAISS-only vs FAISS+Rerank comparison |
| 10 | Summary and extension directions |

---

## Example Queries

```python
ask_gbm("What is the role of MGMT promoter methylation in predicting temozolomide response?")

ask_gbm("What are the current immunotherapy approaches for GBM and the main barriers to efficacy?")

ask_gbm("How does IDH mutation status affect prognosis and treatment decisions in glioblastoma?")
```

Each returns a grounded answer with inline citations mapped to source PMIDs and PubMed URLs.

---

## Extending This

**Hybrid search.** Combine FAISS dense retrieval with BM25 sparse retrieval (`rank-bm25`) and fuse scores with Reciprocal Rank Fusion. Often outperforms dense-only on precise entity queries (specific gene names, drug names).

**Sentence-level chunking.** Abstract-level retrieval is coarse. Splitting abstracts into overlapping sentence windows improves precision on multi-faceted queries.

**Full-text.** PubMed Central Open Access provides full-text XML for ~4M papers. The same pipeline scales directly — replace abstract field with full-text sections.

**Persistent vector store.** Swap FAISS for ChromaDB or Weaviate for an updatable index with metadata filtering (year range, journal, study type).

**Streaming.** Use `co.chat_stream()` for real-time token streaming in a web frontend.

---

## Models Used

| Model | Version | Purpose |
|---|---|---|
| `embed-english-v3.0` | Cohere Embed v3 | Document and query embedding |
| `rerank-english-v3.0` | Cohere Rerank v3 | Cross-encoder reranking |
| `command-r-plus-08-2024` | Command R+ | Grounded generation |

---

## Author

**Deborshi Vikramaditya Chakravorty**  
Mathematics, University of Toronto Scarborough  
[deborshi.com](https://deborshi.com) · [GitHub](https://github.com/NaMEleSs0616)  

Long-term research focus: mathematical modelling applied to cancer biology, with specific interest in glioblastoma tumour dynamics and cancer genomics.

---

## License

MIT — see [LICENSE](LICENSE).
