# Concept: Embeddings Intuition

- **Target depth:** Working + Implement API/local embeddings
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Dense vectors (`intuition`):**
  - [ ] Mapping text into fixed-length float arrays (e.g., 384 or 1536 dims)
  - [ ] Similar meanings sit close together in vector space
- [ ] **Dimensions and trade-offs (`working`):**
  - [ ] **How deep:** Know higher dims = more storage/RAM and slightly higher
    recall; Matryoshka dims trade minimal accuracy for smaller indexes
  - [ ] Why query and document must use the exact same embedding model
- [ ] **Semantic vs. lexical blind spots (`working`):**
  - [ ] Strong on synonyms ("car" <-> "automobile")
  - [ ] Weak on exact IDs, SKUs, error codes (`ERR_402`), and rare names
- [ ] **Generating embeddings (`implement`):**
  - [ ] Batching API calls vs. running small local models (`bge-small`)

## Skip For Now

- Contrastive loss equations and bi-encoder training loops
- Dimensionality reduction math (PCA / UMAP derivations)

## Must-Answer Questions

- [ ] Why does changing your embedding model force a full re-index of data?
- [ ] Give two query types where pure semantic embeddings perform poorly.
- [ ] How do embedding dimensions impact RAM, disk, and query latency?
- [ ] Why must document ingestion embed in batches instead of 1 item per call?
