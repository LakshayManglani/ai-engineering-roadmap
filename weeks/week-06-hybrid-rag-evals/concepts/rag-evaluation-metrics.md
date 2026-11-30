# Concept: RAG Evaluation Metrics

- **Target depth:** Implement in eval suite
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Retrieval metrics (`implement`):**
  - [ ] `Recall@K`: Was the needed source chunk present in the top `K` results?
  - [ ] `MRR` (Mean Reciprocal Rank): How high up (`1/rank`) did it appear?
  - [ ] **How deep:** Implement `Recall@5` and `MRR` in 15 lines of code
- [ ] **Generation metrics (`implement`):**
  - [ ] **Faithfulness (groundedness):** Does every claim follow *only* from
    retrieved context (no hallucinated extras)?
  - [ ] **Answer relevance:** Did it actually answer the user's question?
- [ ] **Diagnostic matrix (`working`):**
  - [ ] Low Recall@5 -> fix chunking, metadata, hybrid search, or query rewrite
  - [ ] High Recall@5 + Low Faithfulness -> fix system prompt or model

## Skip For Now

- Academic BLEU/ROUGE/BERTScore metrics for open-ended RAG QA

## Must-Answer Questions

- [ ] Why must RAG evals score retrieval and generation separately?
- [ ] What is the difference between `Recall@5 = 0.80` and `MRR = 0.40`?
- [ ] Can an answer be 100% faithful to context yet score low on relevance?
- [ ] If Recall@5 is `95%` but users still see wrong answers, what do you fix?
