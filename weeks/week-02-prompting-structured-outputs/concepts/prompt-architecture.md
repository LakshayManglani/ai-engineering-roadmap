# Concept: Prompt Architecture

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Instruction hierarchy (`working`):**
  - [ ] `system` (rules, persona, output format) vs. `user` (untrusted data)
  - [ ] Why user text must never override system constraints
- [ ] **Clear task framing (`implement`):**
  - [ ] Separating instructions, rules, context, and input with delimiters
  - [ ] Specifying explicit edge-case behavior (e.g., `return null if missing`)
- [ ] **Shot selection (`working`):**
  - [ ] Zero-shot (simple tasks) vs. few-shot (2-5 concrete edge examples)
  - [ ] **How deep:** Know why diverse edge-case examples beat long prose rules
- [ ] **Reasoning vs. direct output (`intuition`):**
  - [ ] When brief step-by-step reasoning improves classification/extraction
  - [ ] Trade-off: higher output tokens and latency

## Skip For Now

- Academic prompt optimization papers (e.g., DSPy compiler internals)
- Model-specific "magic phrases" or viral prompt hacks

## Must-Answer Questions

- [ ] Why should untrusted user input sit inside clear XML/markdown delimiters?
- [ ] When do 3 few-shot examples outperform 20 lines of system rules?
- [ ] What happens when you omit explicit rules for missing or ambiguous fields?
- [ ] When does asking for step-by-step reasoning hurt latency unnecessarily?
