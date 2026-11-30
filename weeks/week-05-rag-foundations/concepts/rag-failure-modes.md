# Concept: RAG Failure Modes

- **Target depth:** Working (Debug mindset)
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Separating retrieval vs. generation errors (`working`):**
  - [ ] Retrieval miss: answer chunk was never in `top_k`
  - [ ] Generation miss: chunk *was* in `top_k`, but LLM ignored or misread it
- [ ] **Common retrieval failures (`working`):**
  - [ ] Bad chunk split cutting key context in half
  - [ ] Conversational follow-ups ("How do I configure *it*?") lacking keywords
- [ ] **Context failures (`intuition`):**
  - [ ] Lost-in-the-middle: important facts buried in huge noisy prompts
  - [ ] Conflicting or outdated chunks in the index

## Skip For Now

- Complex query decomposition trees before learning basic hybrid search

## Must-Answer Questions

- [ ] If RAG gives a wrong answer, what is the very first log you inspect?
- [ ] Why do follow-up chat queries ("how much does it cost?") fail retrieval?
- [ ] How do you distinguish a chunking bug from a generation prompt bug?
- [ ] Why can stale docs in an index silently poison an otherwise good LLM?
