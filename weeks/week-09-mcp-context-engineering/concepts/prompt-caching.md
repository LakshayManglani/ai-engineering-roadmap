# Concept: Prompt Caching

- **Target depth:** Intuition + Practical prompt ordering
- **Estimated time:** 1 hour
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **KV-cache prefix reuse (`intuition`):**
  - [ ] Providers cache identical prompt prefixes to skip recomputing prefill
  - [ ] Cuts cached input cost and TTFT significantly on long system/doc prompts
- [ ] **Cache-friendly prompt ordering (`implement`):**
  - [ ] Put static instructions, tool schemas, and reference docs FIRST
  - [ ] Put dynamic timestamps, user IDs, and per-turn queries LAST
- [ ] **Cache busting traps (`working`):**
  - [ ] Injecting `now()` timestamps or shuffled tool order at index 0

## Skip For Now

- Low-level GPU KV-cache tensor allocation internals (PagedAttention math)

## Must-Answer Questions

- [ ] Why does placing a live timestamp at the top of a system prompt break
  prompt caching?
- [ ] Which two metrics improve when prefix caching hits consistently?
- [ ] How should you order system rules, tools, docs, and user query?
- [ ] When is a prompt too short for caching to provide any benefit?
