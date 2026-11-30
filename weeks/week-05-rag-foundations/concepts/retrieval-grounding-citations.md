# Concept: Retrieval, Grounding, and Citations

- **Target depth:** Implement in production code
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Context assembly (`implement`):**
  - [ ] Formatting retrieved chunks with explicit `[source_id]` tags
  - [ ] Ordering and deduplicating adjacent chunks from the same section
- [ ] **Strict grounding prompts (`implement`):**
  - [ ] Instructing the model to answer *only* from provided `[chunk]` context
  - [ ] Handling "not enough evidence" via explicit abstention rules
- [ ] **Inline citations (`implement`):**
  - [ ] Requiring `[1]`, `[2]` citations mapped to real chunk IDs/URLs
  - [ ] Verifying cited IDs actually exist in the retrieved set before display
- [ ] **Abstention threshold (`working`):**
  - [ ] Refusing early when top retrieval score falls below a tested floor

## Skip For Now

- Training custom citation verification NLI models

## Must-Answer Questions

- [ ] Why must you verify that returned `[citation_id]`s existed in retrieval?
- [ ] How do clear abstention rules reduce user-visible hallucinations?
- [ ] Why should retrieved text stay wrapped in XML/delimiters in the prompt?
- [ ] What goes wrong if you stuff 30 chunks into context "just in case"?
