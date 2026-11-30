# Concept: Tracing, Cost, and Latency

- **Target depth:** Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Traces and spans (`working`):**
  - [ ] Trace = full user request; Span = one step (retrieval, LLM, repair)
  - [ ] Attaching `prompt_version`, `model`, `user_id`, and `eval_score` tags
- [ ] **Latency metrics (`working`):**
  - [ ] TTFT (time to first token) vs. total end-to-end latency
  - [ ] Tracking P50 (median) and P95 (tail latency) instead of averages
- [ ] **Token and cost accounting (`implement`):**
  - [ ] Separating input vs. output vs. cached token costs per trace
  - [ ] Flagging unexpected token spikes from retries or long contexts

## Skip For Now

- Distributed OpenTelemetry kernel/eBPF tracing internals

## Must-Answer Questions

- [ ] Why does average latency hide bad user experiences compared to P95?
- [ ] What metadata must every LLM span record to debug regressions fast?
- [ ] How do traces help pinpoint whether latency came from retrieval or LLM?
- [ ] Why is tracking prompt versions alongside traces mandatory in prod?
