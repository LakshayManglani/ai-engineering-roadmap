# Concept: LLM APIs and Streaming

- **Target depth:** Implement in production code
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Stateless chat completion shape (`implement`):**
  - [ ] Sending full `messages` array (`system`, `user`, `assistant`) each call
  - [ ] Why the server stores no memory unless you persist and resend history
- [ ] **Streaming responses (`implement`):**
  - [ ] Server-Sent Events (SSE) chunks vs. blocking JSON responses
  - [ ] Time-to-first-token (TTFT) UX benefit vs. total latency
- [ ] **Usage and billing metadata (`working`):**
  - [ ] Reading `input_tokens`, `output_tokens`, and `finish_reason`
  - [ ] Handling `finish_reason = length` vs. `stop` vs. safety filter
- [ ] **Reliability basics (`implement`):**
  - [ ] Handling HTTP `429` rate limits and `5xx` transient errors
  - [ ] Exponential backoff with jitter + request timeouts

## Skip For Now

- Multi-provider load balancing gateways (covered in Week 10)
- Fine-tuning endpoints and batch async APIs

## Must-Answer Questions

- [ ] Why must your application manage chat history if LLM APIs are stateless?
- [ ] What user-facing bug happens if you ignore `finish_reason == "length"`?
- [ ] Why is jitter important in retry backoff when hitting `429` rate limits?
- [ ] How do you compute exact request cost from response usage fields?
