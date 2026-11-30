# Concept: Caching and Model Routing

- **Target depth:** Working + Implement exact cache & router
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Two cache tiers (`working`):**
  - [ ] **Exact-match cache (Redis):** Hash `(model, system, messages, temp=0)`
  - [ ] **Semantic cache (vector):** Reuse answer if query similarity `>= 0.95`
  - [ ] **How deep:** Know semantic cache risks (false positives on negated or
    date-sensitive queries like "today's orders")!
- [ ] **Model routing (`implement`):**
  - [ ] Route easy tasks (classification, rewrite) to fast/cheap small models
  - [ ] Escalate hard reasoning or low-confidence cases to frontier models

## Skip For Now

- Learned neural router classifiers trained on proprietary preference data

## Must-Answer Questions

- [ ] What inputs must be included in an exact-match Redis cache key?
- [ ] Give an example where a semantic cache returns a dangerously wrong hit.
- [ ] How do you measure whether routing easy queries to a small model hurt
  quality?
- [ ] Why should `temperature > 0` calls generally bypass exact caching?
