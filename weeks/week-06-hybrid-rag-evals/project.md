# Week 06 Project: Production Hybrid RAG API with Benchmark Suite

Upgrade your Week 05 RAG assistant with hybrid search (`pgvector` + BM25 RRF),
optional reranking, and an automated retrieval + faithfulness eval suite.

## Concepts Applied

- [Hybrid Search and RRF](concepts/hybrid-search-rrf.md)
- [Reranking](concepts/reranking.md)
- [RAG Evaluation Metrics](concepts/rag-evaluation-metrics.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** Postgres (`pgvector` + `tsvector`) with `pytest` or
  `vitest` evals

## Build Milestones

- [ ] Add `tsvector` full-text search alongside `pgvector` cosine search.
- [ ] Implement Reciprocal Rank Fusion (`k=60`) returning top-20 candidates.
- [ ] Add multi-turn query rewriting before retrieval for follow-up questions.
- [ ] Optionally rerank top-20 -> top-5 and measure added latency vs. gain.
- [ ] Build a 35-question eval set (labeled with expected chunk IDs).
- [ ] Measure `Recall@5`, `MRR`, and LLM-judge faithfulness for:
  vector-only vs. hybrid RRF vs. hybrid + rerank.

## Done When

- [ ] You have reproducible numbers proving hybrid beats vector-only on exact
  terms without hurting semantic queries.
