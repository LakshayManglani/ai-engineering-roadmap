# Week 11 Project: Prompted Frontier vs. Open-Weight Benchmark

Benchmark a small open-weight model (local Ollama or free Groq/HF endpoint)
against a frontier model on your Week 03/06 eval suite to quantify trade-offs.

## Concepts Applied

- [Prompting vs. RAG vs. Fine-Tuning](concepts/prompt-vs-rag-vs-finetune.md)
- [SFT and LoRA Intuition](concepts/sft-lora-intuition.md)
- [Open Weights and Quantization](concepts/open-weights-quantization.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** Existing Week 03 eval harness + Ollama or Groq API

## Build Milestones

- [ ] Run your 25-case eval suite on 3 tiers: frontier, mid, and 7B-8B open.
- [ ] Optionally test a 4-bit local GGUF model via Ollama on CPU/Colab.
- [ ] Measure accuracy %, schema validity %, P95 latency, and cost per 1k runs.
- [ ] Export 20 passing frontier traces into clean `(messages)` SFT JSONL format
  and validate schema cleanliness (practice dataset curation).
- [ ] Write a 1-page decision memo: "Do we prompt, RAG, route, or fine-tune?"

## Done When

- [ ] You have real benchmark numbers showing where small open models match
  frontier accuracy and where they break.
