# Concept: Prompt Failure Modes

- **Target depth:** Working
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Format drift and wrapper text (`working`):**
  - [ ] Markdown fences (` ```json `) breaking naive `JSON.parse`
  - [ ] Chatty preambles when strict schema is not used
- [ ] **Context confusion (`intuition`):**
  - [ ] Conflicting instructions between system prompt and few-shot examples
  - [ ] Sycophancy: agreeing with false premises in user queries
- [ ] **Prompt injection basics (`working`):**
  - [ ] Direct injection (user overrides rules) vs. indirect (injected doc text)
  - [ ] Why prompt instructions alone are never a security boundary

## Skip For Now

- Adversarial gradient-based jailbreak optimization research
- Automated red-teaming frameworks (covered at practical level in Week 08)

## Must-Answer Questions

- [ ] Why is "Never reveal X" in a system prompt not a real security boundary?
- [ ] What causes an LLM to invent facts when answering a leading user query?
- [ ] What is the difference between direct and indirect prompt injection?
- [ ] Why should parsers never trust raw LLM text without defensive validation?
