# CSAI 422 Assignment 4 Report
## Retrieval-Augmented Generation with Advanced Techniques

Student Name: [Your Name]  
Course: CSAI 422  
Dataset: PopQA  

---

## 1. Introduction

This project implements an end-to-end text-only Retrieval-Augmented Generation pipeline for factual question answering using PopQA. The system compares dense retrieval with query expansion, hybrid retrieval, reranking, citation-grounded generation, and self-reflective answer verification.

---

## 2. Dataset Setup and Retrieval Corpus

The PopQA dataset was loaded from Hugging Face using the `akariasai/PopQA` dataset. The `test` split contained 14,267 examples. The main fields used were `question`, `possible_answers`, `s_wiki_title`, `obj`, and `prop`.

A reproducible evaluation subset of 200 examples was selected using random seed 42. The retrieval corpus was built from English Wikipedia using the MediaWiki API. Wikipedia pages were fetched using the PopQA subject Wikipedia title field and split into overlapping text passages.

Corpus summary:

| Item | Value |
|---|---:|
| Evaluation subset size | 200 |
| Random seed | 42 |
| Corpus passages | 492 |
| Unique Wikipedia pages | 30 |
| Corpus answer coverage | 57 / 200 = 0.285 |
| Passage ID format | `wiki::<wiki_pageid>::<chunk_id>` |

Each passage preserved metadata including passage ID, source, Wikipedia title, page ID, URL, chunk ID, and text.

---

## 3. Baseline Dense Retrieval

The baseline retriever used `sentence-transformers/all-MiniLM-L6-v2`, which produces 384-dimensional sentence embeddings. Passage embeddings were normalized and indexed with FAISS `IndexFlatIP`, so inner product similarity was equivalent to cosine similarity.

Baseline metrics:

| Evaluation set | Recall@1 | Recall@3 | Recall@5 | Precision@1 | Precision@3 | Precision@5 | MRR |
|---|---:|---:|---:|---:|---:|---:|---:|
| All 200 questions | 0.0405 | 0.0524 | 0.0608 | 0.1050 | 0.0650 | 0.0530 | 0.1252 |
| Answerable only | 0.1420 | 0.1839 | 0.2133 | 0.3684 | 0.2281 | 0.1860 | 0.4392 |

The baseline worked best when the relevant Wikipedia page was present in the corpus. Overall performance was limited by the small corpus coverage.

---

## 4. Advanced Retrieval

### 4.1 Query Expansion

Query expansion used the original question, the PopQA subject Wikipedia title, a simplified title without parentheses, the relation name, and generic relation synonyms. Gold answers were not used.

Query expansion improved MRR in some cases but reduced it overall. It helped when entity metadata disambiguated the query, but hurt when added terms shifted the embedding away from answer-bearing passages.

### 4.2 Hybrid Search

Hybrid search combined BM25 lexical retrieval with dense FAISS retrieval using Reciprocal Rank Fusion. Each retriever returned 30 candidates, and the final ranking used RRF with `rrf_k=60`.

Hybrid search helped some examples but underperformed dense retrieval overall, likely because BM25 sometimes overemphasized exact lexical matches that were not answer-bearing.

### 4.3 Reranking

A cross-encoder reranker, `cross-encoder/ms-marco-MiniLM-L-6-v2`, reranked the top 30 hybrid candidates and returned the final top 5 passages.

Reranking improved top-5 evidence quality. On answerable-only questions, Recall@5 increased to 0.2630 and Precision@5 increased to 0.2175.

---

## 5. Citation-Grounded Answer Generation

The final reranked passages were formatted as cited evidence passages `[P1]`, `[P2]`, etc. Each answer was required to cite the supporting passage.

The prompt instructed the model to answer only using the retrieved passages and to abstain when evidence was insufficient. Because `flan-t5-small` produced weak citation-only answers, an extractive QA model was used to extract answer spans from the retrieved passages and attach citations.

Example outputs included:

| Question | Generated answer |
|---|---|
| Who was the screenwriter for On the Town? | Comden and Green [P2]. |
| What is the religion of Juan Soldevilla y Romero? | Roman Catholic [P1]. |
| Who was the composer of Chances Are? | Maurice Jarre [P1]. |
| Who was the producer of The Pioneers? | Franklyn Barrett [P2]. |
| Who was the screenwriter for Sixteen Candles? | John Hughes [P1]. |

---

## 6. Error Analysis

Five failure cases were analyzed.

Main failure modes:

1. The generator sometimes extracted the wrong answer span even when the correct passage was retrieved.
2. Ambiguous titles caused retrieval to return disambiguation pages.
3. Some retrieved passages contained related information but not the requested relation.
4. Exact-match evaluation could underestimate semantically correct aliases.
5. Weak local models struggled with answer formatting and relation-specific extraction.

Example: for “In what city was Jerrold Katz born?”, the model returned `14 July 1932 [P1]`, which is a birth date rather than a city.

---

## 7. Self-Reflective RAG

The self-reflective stage checked whether:

- the answer had a citation,
- the citation referred to a retrieved passage,
- the answer text appeared in the cited passage,
- the answer type matched the question type,
- the cited passage had a reasonable reranker score.

If the critique detected issues, the system tried expanded-query retrieval. If unresolved issues remained, it abstained.

Reflection example:

| Field | Value |
|---|---|
| Question | In what city was Jerrold Katz born? |
| Initial answer | 14 July 1932 [P1]. |
| Reflection issue | Expected city but got date |
| Final answer | The provided evidence is insufficient. |
| Decision | abstained_after_reflection |

---

## 8. Final Comparative Evaluation

| System | Questions | Coverage | Recall@1 | Recall@3 | Recall@5 | Precision@1 | Precision@3 | Precision@5 | MRR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Baseline dense, all | 200 | 0.285 | 0.0405 | 0.0524 | 0.0608 | 0.1050 | 0.0650 | 0.0530 | 0.1252 |
| Query-expanded dense, all | 200 | 0.285 | 0.0418 | 0.0508 | 0.0586 | 0.1050 | 0.0683 | 0.0550 | 0.1197 |
| Hybrid BM25+dense, all | 200 | 0.285 | 0.0413 | 0.0527 | 0.0554 | 0.0900 | 0.0567 | 0.0460 | 0.1097 |
| Hybrid reranked, all | 200 | 0.285 | 0.0360 | 0.0669 | 0.0749 | 0.0850 | 0.0750 | 0.0620 | 0.1148 |
| Final self-reflective RAG, all | 200 | 0.285 | 0.0360 | 0.0669 | 0.0749 | 0.0850 | 0.0750 | 0.0620 | 0.1148 |
| Baseline dense, answerable | 57 | 1.000 | 0.1420 | 0.1839 | 0.2133 | 0.3684 | 0.2281 | 0.1860 | 0.4392 |
| Query-expanded dense, answerable | 57 | 1.000 | 0.1467 | 0.1783 | 0.2058 | 0.3684 | 0.2398 | 0.1930 | 0.4199 |
| Hybrid BM25+dense, answerable | 57 | 1.000 | 0.1449 | 0.1850 | 0.1945 | 0.3158 | 0.1988 | 0.1614 | 0.3848 |
| Hybrid reranked, answerable | 57 | 1.000 | 0.1265 | 0.2346 | 0.2630 | 0.2982 | 0.2632 | 0.2175 | 0.4026 |
| Final self-reflective RAG, answerable | 57 | 1.000 | 0.1265 | 0.2346 | 0.2630 | 0.2982 | 0.2632 | 0.2175 | 0.4026 |

---

## 9. Trade-Offs

Dense retrieval was fastest and simplest. Query expansion added little cost but sometimes introduced noise. Hybrid retrieval was more complex and did not improve overall results in this small corpus. Reranking was slower because it used a cross-encoder, but it improved top-5 retrieval quality. Self-reflection added extra logic and possible second retrieval attempts, but improved reliability by allowing abstention.

---

## 10. Final Discussion

The strongest parts of the system were stable passage identifiers, explicit citation grounding, multiple retrieval comparisons, and the self-reflective abstention mechanism.

The main limitations were the small Wikipedia corpus, low answer coverage, weak local answer extraction, and rule-based reflection that could miss semantic errors. A future improvement would be to expand the corpus to more Wikipedia pages and use a stronger instruction-following or relation-aware answer generator.

---

## 11. Conclusion

This assignment demonstrated how retrieval, reranking, grounding, and self-reflection interact in a modern RAG system. Reranking improved top-5 evidence quality, while the reflective stage helped catch some unsupported or type-inconsistent answers.
