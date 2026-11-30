# Concept: Document Ingestion and Chunking

- **Target depth:** Implement cleanly
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Parsing messy formats (`working`):**
  - [ ] Cleaning HTML/Markdown/PDF noise (navbars, headers, broken tables)
  - [ ] Preserving document title, headings, URL, and updated timestamp
- [ ] **Chunking strategies (`implement`):**
  - [ ] Fixed-size vs. recursive character/token splitting
  - [ ] Structure-aware splitting (split by Markdown `##` headers/sections)
  - [ ] **How deep:** Understand why `300-800` tokens with `10-15%` overlap is
    a solid starting baseline; skip semantic clustering chunkers for now
- [ ] **Parent-child / heading context (`working`):**
  - [ ] Prepending doc title + section heading onto each chunk before embedding
- [ ] **Idempotent re-ingestion (`implement`):**
  - [ ] Hashing doc content to upsert/delete stale chunks when docs change

## Skip For Now

- Custom OCR neural networks and multimodal layout vision pipelines
- Late-chunking or graph-RAG knowledge-graph extraction

## Must-Answer Questions

- [ ] Why does blind fixed-500-char chunking break code blocks and headings?
- [ ] Why do we prepend parent document/section titles to each embedded chunk?
- [ ] What problem does 10-15% chunk overlap solve, and what does it cost?
- [ ] How do you avoid duplicate or stale chunks when re-indexing updated docs?
