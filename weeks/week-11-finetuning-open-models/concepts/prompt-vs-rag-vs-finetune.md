# Concept: Prompting vs. RAG vs. Fine-Tuning

- **Target depth:** Working decision framework
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Order of escalation (`working`):**
  - [ ] Start with Prompts + Evals (fastest iteration, zero data prep)
  - [ ] Add RAG when the bottleneck is *fresh, private, or cited knowledge*
  - [ ] Add Fine-tuning only when the bottleneck is *style, format, or cost*
- [ ] **Why fine-tuning is bad for facts (`intuition`):**
  - [ ] Weights go stale the next day; cannot easily cite or delete facts
- [ ] **Distillation pattern (`working`):**
  - [ ] Using strong frontier model outputs (verified by evals!) to train a
    tiny cheap model for a narrow repetitive task

## Skip For Now

- Continual pretraining on billion-token domain corpora

## Must-Answer Questions

- [ ] Why is fine-tuning the wrong tool for answering changing company policies?
- [ ] Give two scenarios where fine-tuning beats long few-shot system prompts.
- [ ] What must you already have built *before* fine-tuning a model makes sense?
- [ ] How does model distillation cut latency and cost on high-volume tasks?
