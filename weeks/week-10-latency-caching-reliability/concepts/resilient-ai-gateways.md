# Concept: Resilient AI Gateways

- **Target depth:** Implement in backend code
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Provider fallback chains (`implement`):**
  - [ ] Primary provider -> secondary provider (e.g., Gemini -> Groq/OpenAI)
  - [ ] Mapping provider-specific errors and schemas behind one interface
- [ ] **Circuit breakers (`working`):**
  - [ ] Trip open temporarily after consecutive `5xx`/timeouts to stop piling on
  - [ ] Half-open probe to recover automatically
- [ ] **Graceful degradation (`working`):**
  - [ ] Returning cached/keyword results or clear fallback UX if all LLMs fail

## Skip For Now

- Multi-region active-active bare-metal GPU cluster load balancers

## Must-Answer Questions

- [ ] Why does retrying a dead primary provider 5 times hurt P95 latency?
- [ ] How does a circuit breaker protect both latency and error budgets?
- [ ] What risk arises when your fallback provider uses a smaller/weaker model?
- [ ] How should your UI behave if every external LLM provider is down?
