# Concept: Open Weights and Quantization

- **Target depth:** Working (Sizing & inference trade-offs)
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Model sizing math (`working`):**
  - [ ] FP16 rule of thumb: ~`2 bytes`/param (8B model ≈ 16GB + KV cache)
  - [ ] INT4 / 4-bit quantized: ~`0.5 bytes` per parameter (8B ≈ 4-6GB RAM/VRAM)
- [ ] **Quantization trade-offs (`intuition`):**
  - [ ] Formats: GGUF (CPU/laptop via Ollama/llama.cpp) vs. AWQ/FP8 (GPU/vLLM)
  - [ ] Slight drop on tricky reasoning/coding vs. huge speed and cost savings
- [ ] **When to self-host vs. API (`working`):**
  - [ ] Privacy/compliance, predictable high throughput, or offline local apps
  - [ ] Why bursty low-traffic apps are far cheaper on serverless APIs

## Skip For Now

- Writing custom quantization kernels or multi-node tensor parallelism

## Must-Answer Questions

- [ ] Roughly how much memory does an 8B model need in FP16 vs. 4-bit INT4?
- [ ] Why can a 7B model still OOM a 16GB GPU if `context_length` is huge?
- [ ] When is running an open-weight model on your own GPU more expensive than
  paying a hosted API?
- [ ] What is the difference between GGUF (local/CPU) and vLLM/FP8 serving?
