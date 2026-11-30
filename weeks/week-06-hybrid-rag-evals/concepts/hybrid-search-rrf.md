# Concept: Hybrid Search and RRF

- **Target depth:** Implement in SQL / search code
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Why combine lexical + dense (`working`):**
  - [ ] Sparse BM25 / Postgres `tsvector` catches exact IDs, acronyms, names
  - [ ] Dense vector catches concepts, paraphrases, and synonyms
- [ ] **Reciprocal Rank Fusion (RRF) (`implement`):**
  - [ ] Score formula: `sum(1 / (k + rank_i))` (typically `k = 60`)
  - [ ] **How deep:** Know why rank-based fusion beats averaging raw scores
    (incompatible BM25 vs. cosine scales!)
- [ ] **Query rewriting (`working`):**
  - [ ] Rewriting multi-turn pronouns ("it", "that error") into standalone
    search queries using conversation history

## Skip For Now

- Learned sparse retrieval models (SPLADE) and custom BM25 C++ engines

## Must-Answer Questions

- [ ] Why can you not simply average raw BM25 scores with cosine similarity?
- [ ] What does `k = 60` control in Reciprocal Rank Fusion?
- [ ] Give a concrete user query where hybrid search rescues pure vector search.
- [ ] Why should query rewriting happen *before* retrieval in multi-turn chat?
