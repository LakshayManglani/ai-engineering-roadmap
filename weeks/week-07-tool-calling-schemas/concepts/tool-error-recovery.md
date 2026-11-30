# Concept: Tool Error Recovery

- **Target depth:** Implement
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Argument validation before run (`implement`):**
  - [ ] Validate tool JSON with Pydantic/Zod before touching DB or HTTP APIs
  - [ ] Catch invalid IDs, out-of-range dates, or SQL/path traversal patterns
- [ ] **Actionable error results (`implement`):**
  - [ ] Return concise error strings (`"Invalid status. Use: open, closed"`)
    instead of throwing unhandled 500s or stack traces
  - [ ] Distinguish retryable errors (timeout) vs. terminal errors (forbidden)
- [ ] **Output truncation (`working`):**
  - [ ] Truncating giant 50KB API/DB payloads before stuffing back into context

## Skip For Now

- Distributed saga rollbacks across external SaaS APIs

## Must-Answer Questions

- [ ] Why should validation errors be returned to the LLM instead of crashing?
- [ ] Why must raw stack traces or DB secrets never enter `tool_result`?
- [ ] What happens to cost and accuracy if a tool returns a 40k-token JSON blob?
- [ ] How do you handle a tool that fails twice in a row on the same step?
