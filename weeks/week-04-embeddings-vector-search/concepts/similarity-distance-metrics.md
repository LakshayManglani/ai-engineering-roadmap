# Concept: Similarity and Distance Metrics

- **Target depth:** Working + Implement cosine similarity
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Core metrics (`working`):**
  - [ ] Cosine similarity (`-1` to `1`): angle between vectors (ignores length)
  - [ ] Dot product (inner product): fast when vectors are unit-normalized
  - [ ] Euclidean (`L2`) distance: straight-line distance
- [ ] **Normalization (`working`):**
  - [ ] For unit-length vectors, cosine similarity equals dot product
  - [ ] Why normalizing once at ingest speeds up retrieval
- [ ] **Implement from scratch (`implement`):**
  - [ ] Write cosine similarity in 8 lines of Python or TypeScript (no ML lib)
- [ ] **Score thresholds (`working`):**
  - [ ] Why raw similarity scores are relative and model-specific

## Skip For Now

- High-dimensional geometry proofs and curse-of-dimensionality theorems

## Must-Answer Questions

- [ ] When are cosine similarity and dot product mathematically identical?
- [ ] Why is a `0.75` cosine threshold not transferable across two models?
- [ ] What bug occurs if your database uses `L2` distance while you rank high-
  score-first?
- [ ] Why do normalized embeddings make vector index comparisons faster?
