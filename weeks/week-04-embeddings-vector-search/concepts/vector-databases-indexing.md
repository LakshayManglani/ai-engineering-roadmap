# Concept: Vector Databases and Indexing

- **Target depth:** Working + Implement `pgvector` or Qdrant
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Exact KNN vs. ANN (`intuition`):**
  - [ ] Exact scan (`O(N)`) is fine up to ~10k-50k small rows
  - [ ] Approximate Nearest Neighbor (ANN) trades tiny recall for fast search
- [ ] **HNSW index (`working — scope tightly`):**
  - [ ] **How deep:** Multi-layer proximity graph; know `m` (edges) and
    `ef_search` (accuracy vs. latency knob) — skip graph construction math
- [ ] **Metadata filtering (`implement`):**
  - [ ] Pre-filtering vs. post-filtering (`WHERE tenant_id = X`)
  - [ ] Why post-filtering can return fewer than `top_k` results
- [ ] **Database choice (`working`):**
  - [ ] Postgres `pgvector` (great default with relational data) vs. Qdrant

## Skip For Now

- Implementing HNSW or Product Quantization (PQ) in C++/Rust from scratch
- Multi-shard distributed consensus inside vector clusters

## Must-Answer Questions

- [ ] When is exact brute-force search better than building an HNSW index?
- [ ] What bug happens if you filter by `tenant_id` *after* fetching `top_k=5`?
- [ ] Why is `pgvector` often preferred over a separate vector DB early on?
- [ ] Which HNSW query parameter lets you trade latency for higher recall?
