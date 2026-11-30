# Concept: AI Security and Privacy

- **Target depth:** Working + Implement core boundaries
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Tenant isolation in RAG (`implement`):**
  - [ ] Always enforce `tenant_id` / ACL filter *inside* the DB query before
    ranking — never rely on prompt rules to hide another user's docs
- [ ] **PII and secret hygiene (`working`):**
  - [ ] Redact API keys, emails, and SSNs before sending logs or LLM calls
  - [ ] Understand provider zero-data-retention (ZDR) vs. free-tier logging
- [ ] **Abuse and cost protection (`implement`):**
  - [ ] Per-user rate limits, max input chars, and token quota caps

## Skip For Now

- Formal SOC2/HIPAA audit paperwork and homomorphic encryption

## Must-Answer Questions

- [ ] How can a shared vector database accidentally leak another user's docs?
- [ ] Why must API keys and user PII be scrubbed before writing trace logs?
- [ ] What happens to your OpenAI/Gemini bill without per-user token/rate caps?
- [ ] Why is "free API tier" often unsuitable for sensitive customer data?
