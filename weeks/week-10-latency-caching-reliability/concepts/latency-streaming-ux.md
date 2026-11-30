# Concept: Latency and Streaming UX

- **Target depth:** Working + Implement
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Key latency metrics (`working`):**
  - [ ] TTFT (Time to First Token): prefill + queue delay before byte 1
  - [ ] TPOT / TPS: tokens per second during decode
  - [ ] End-to-end latency = `TTFT + (output_tokens / TPS)`
- [ ] **Cutting real and perceived latency (`implement`):**
  - [ ] Streaming progress status events (e.g., "Searching docs...")
  - [ ] Running independent LLM/retrieval calls in parallel (`Promise.all` /
    `asyncio.gather`)
  - [ ] Trimming verbose output instructions (output tokens dominate latency!)

## Skip For Now

- Custom CUDA kernel speculative decoding implementations

## Must-Answer Questions

- [ ] Why does cutting output tokens by 50% speed up response time much more
  than cutting input tokens by 50%?
- [ ] How do streaming status events reduce perceived latency in agentic UIs?
- [ ] When can two LLM steps inside a workflow run concurrently?
- [ ] Why is TTFT especially sensitive to prompt size before prefix caching?
