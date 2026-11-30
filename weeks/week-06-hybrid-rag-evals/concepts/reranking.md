# Concept: Reranking

- **Target depth:** Intuition + Working integration
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Bi-encoder vs. cross-encoder (`intuition`):**
  - [ ] Bi-encoder embeds query & docs separately (fast, precomputable)
  - [ ] Cross-encoder reads `(query, doc)` together (much sharper relevance,
    but cannot precompute — too slow for 1M docs!)
- [ ] **Two-stage retrieval pattern (`working`):**
  - [ ] Stage 1: Fast hybrid search fetches top `20-50` candidates
  - [ ] Stage 2: Reranker scores those `20-50` and keeps top `5` for the LLM
- [ ] **Latency vs. accuracy trade-off (`working`):**
  - [ ] When reranking adds clear accuracy gain vs. unnecessary 150ms latency

## Skip For Now

- Training custom cross-encoder models or distillation architectures

## Must-Answer Questions

- [ ] Why can a cross-encoder not replace vector DB indexing over 100k docs?
- [ ] What happens to token cost and prompt noise when Stage 2 keeps top 5 vs
  dumping all 30 Stage 1 results into the LLM?
- [ ] Why does a two-stage pipeline deliver both high speed and high precision?
- [ ] When should you skip a neural reranker to keep latency low?
