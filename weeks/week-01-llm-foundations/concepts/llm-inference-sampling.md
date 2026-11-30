# Concept: LLM Inference and Sampling

- **Target depth:** Intuition + Working API parameters
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Autoregressive generation (`intuition`):**
  - [ ] Model predicts one next-token probability distribution per step
  - [ ] Prefill (input prompt) vs. decode (one output token at a time)
- [ ] **Context window (`working`):**
  - [ ] Max input + output tokens per request
  - [ ] Why latency and memory grow as context grows
- [ ] **Sampling parameters (`implement`):**
  - [ ] `temperature`: `0` (near-deterministic) vs. `0.7-1.0` (creative)
  - [ ] `top_p` (nucleus sampling): keep smallest token set summing to `p`
  - [ ] `max_tokens`: hard cap on output budget and truncation risk
  - [ ] `stop` sequences: halt generation cleanly at markers

## Skip For Now

- Transformer self-attention matrix equations and softmax derivations
- KV-cache GPU memory paging algorithms (covered at intuition level in W09)

## Must-Answer Questions

- [ ] Why is `temperature=0` recommended for extraction and `>0` for ideation?
- [ ] Why should you avoid tuning both `temperature` and `top_p` aggressively
  at the same time?
- [ ] How does `max_tokens` save cost, and what breaks if it is set too low?
- [ ] Why is input-token processing much faster per token than output decode?
