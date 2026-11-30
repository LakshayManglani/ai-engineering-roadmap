# Concept: Tokenization

- **Target depth:** Working + Implement `encode`/`decode`
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **What a token is (`intuition`):**
  - [ ] Subword units vs. characters vs. whole words
  - [ ] Why LLMs read integer token IDs, not raw strings
- [ ] **BPE / subword algorithms (`intuition only`):**
  - [ ] Frequent character pairs merge into common subwords
  - [ ] **How deep:** Understand why rare words or non-English split more
- [ ] **Encode and decode (`implement`):**
  - [ ] Run `encode(text) -> list[int]` and `decode(ids) -> text` in code
  - [ ] Inspect token boundaries on English, JSON, code, and whitespace
- [ ] **Vocabulary (`working — scope tightly`):**
  - [ ] **How deep:** Know typical sizes (e.g., ~32k-100k+ IDs) and the
    trade-off between bigger vocab (shorter sequences, larger embedding matrix)
    and smaller vocab (longer sequences, higher latency/cost)
  - [ ] Why each model family has its own incompatible tokenizer
- [ ] **Special tokens (`working`):**
  - [ ] Role markers, end-of-text (`EOS`), and pad/stop tokens
- [ ] **Token budgeting (`implement`):**
  - [ ] Rule of thumb (~1 token ≈ 4 English chars or 0.75 words)
  - [ ] Why JSON/whitespace inflates token count and API cost

## Skip For Now

- Implementing BPE merge training from scratch
- Embedding matrix math and tokenizer regex internals

## Must-Answer Questions

- [ ] Why do two strings with equal word counts cost different token amounts?
- [ ] What happens if you estimate tokens using `tiktoken` for a different
  model family?
- [ ] How does vocabulary size affect context efficiency vs. model size?
- [ ] Why can trailing spaces or JSON formatting change token boundaries?
