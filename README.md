# CSAI 422 Assignment 4: Advanced Retrieval-Augmented Generation

This repository contains my implementation for CSAI 422 Assignment 4: Retrieval-Augmented Generation with Advanced Techniques.

The project builds an end-to-end text-only RAG pipeline for factual question answering using the PopQA benchmark. The system includes:

- PopQA dataset loading and preprocessing
- Wikipedia-based retrieval corpus construction
- Dense retrieval with sentence-transformer embeddings and FAISS
- Baseline retrieval evaluation
- Metadata-assisted query expansion
- BM25 + dense hybrid search using Reciprocal Rank Fusion
- Cross-encoder reranking
- Citation-grounded answer generation
- Prompt design for grounded QA
- Error analysis
- Rule-based self-reflective RAG with abstention

## Files

- `CSAI422_Assignment4_RAG.ipynb` — main notebook
- `requirements.txt` — Python dependencies
- `artifacts/` — generated outputs, metrics, summaries, and examples
- `report.pdf` — final written report
- `screenshots/` — screenshots of key notebook outputs

## Setup

Install dependencies:

```bash
pip install -r requirements.txt
