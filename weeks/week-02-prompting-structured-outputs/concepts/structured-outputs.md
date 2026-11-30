# Concept: Structured Outputs and Schemas

- **Target depth:** Implement in production code
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **JSON mode vs. Strict JSON Schema (`working`):**
  - [ ] JSON mode only guarantees valid JSON syntax, not your exact keys/types
  - [ ] Constrained decoding / Strict Schema guarantees schema adherence
- [ ] **Schema design for LLMs (`implement`):**
  - [ ] Keep schemas flat where possible; use enums for fixed categories
  - [ ] Put field descriptions directly in schema properties (Pydantic/Zod)
  - [ ] Include explicit `null` / `"unknown"` options to prevent guessing
- [ ] **Runtime validation and repair (`implement`):**
  - [ ] Validate parsed output with Pydantic (Python) or Zod/TypeBox (TS)
  - [ ] Feed validation error back in a bounded 1-2 retry repair loop
  - [ ] Return typed fallback/error cleanly if retries exhaust

## Skip For Now

- Writing custom CFG/regex logit processors from scratch
- Nested 6-level recursive JSON schemas

## Must-Answer Questions

- [ ] What is the critical difference between JSON mode and Strict JSON Schema?
- [ ] Why do nullable fields and enums reduce hallucinated values?
- [ ] Why must a schema repair retry loop have a strict max-retry cap?
- [ ] How do schema property descriptions act as part of your prompt?
