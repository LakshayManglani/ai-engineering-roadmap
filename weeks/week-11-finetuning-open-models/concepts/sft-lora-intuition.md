# Concept: SFT and LoRA Intuition

- **Target depth:** Intuition + Dataset prep basics
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Supervised Fine-Tuning (SFT) (`intuition`):**
  - [ ] Training on `(messages -> desired_assistant_response)` JSONL pairs
  - [ ] **How deep:** Know data quality/diversity (500 clean examples) beats
    50,000 noisy synthetic rows; skip PyTorch training loop math
- [ ] **LoRA / QLoRA (`intuition only`):**
  - [ ] Freeze base weights; train tiny low-rank adapter matrices (`<1%` params)
  - [ ] Why LoRA cuts GPU memory and lets one base server host many adapters
- [ ] **Failure modes (`working`):**
  - [ ] Overfitting on narrow prompts and catastrophic forgetting of general IQ

## Skip For Now

- Matrix SVD math, optimizer AdamW states, and RLHF/GRPO derivations

## Must-Answer Questions

- [ ] Why does LoRA use dramatically less GPU VRAM than full fine-tuning?
- [ ] What happens if your fine-tuning dataset has 20% noisy or wrong labels?
- [ ] What is catastrophic forgetting, and how do held-out evals catch it?
- [ ] Why is a golden eval suite mandatory before and after any SFT run?
