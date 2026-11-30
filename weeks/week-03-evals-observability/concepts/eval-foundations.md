# Concept: Eval Foundations

- **Target depth:** Implement in test suites
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Why "looks good on 3 prompts" fails (`intuition`):**
  - [ ] Non-determinism and silent regressions when tweaking prompts/models
- [ ] **Golden datasets (`implement`):**
  - [ ] Curating 20-50 real inputs including edge cases and failure examples
  - [ ] Pairing inputs with expected labels, constraints, or reference answers
- [ ] **Types of graders (`implement`):**
  - [ ] Code assertions (JSON valid, exact match, regex, latency `< X ms`)
  - [ ] Semantic / rubric graders (for open-ended text)
  - [ ] **How deep:** Prefer deterministic code checks over LLM judges wherever
    possible

## Skip For Now

- Academic NLP metrics like BLEU, ROUGE, or perplexity derivations

## Must-Answer Questions

- [ ] Why is fixing a prompt by eyeballing 2 examples dangerous in production?
- [ ] Which parts of an LLM output should use deterministic checks vs. judges?
- [ ] What belongs inside a good 30-case golden evaluation dataset?
- [ ] Why should eval datasets come from real user failures over time?
