# Week 04 Project: Semantic Code and Docs Search Engine

Build a semantic search API and CLI over a real folder of markdown docs or
code files with metadata filtering (by folder/tag) and HNSW indexing.

## Concepts Applied

- [Embeddings Intuition](concepts/embeddings-intuition.md)
- [Similarity and Distance Metrics](concepts/similarity-distance-metrics.md)
- [Vector Databases and Indexing](concepts/vector-databases-indexing.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** Docker PostgreSQL + `pgvector` (or Qdrant) + free
  Gemini or local `bge-small` embeddings

## Build Milestones

- [ ] Write cosine similarity from scratch and verify against DB scores on 5
  test vectors.
- [ ] Ingest 100+ doc snippets in batches with metadata (`source`, `tag`).
- [ ] Create an HNSW cosine index in `pgvector` (or Qdrant collection).
- [ ] Expose `/search?q=...&tag=...&k=5` returning snippets and scores.
- [ ] Test 10 synonym queries vs. 5 exact-error-code queries and document hits.

## Done When

- [ ] Metadata filters never leak items from another tag or shrink `top_k`.
- [ ] You can explain where semantic search missed exact keyword matches.
