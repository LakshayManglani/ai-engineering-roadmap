# Week 03 Project: Automated Eval Harness and Trace Logger

Add an automated evaluation runner and span-level tracing to your Week 02
extractor so you can compare two prompts or models quantitatively.

## Concepts Applied

- [Eval Foundations](concepts/eval-foundations.md)
- [LLM-as-a-Judge](concepts/llm-as-judge.md)
- [Tracing, Cost, and Latency](concepts/tracing-cost-latency.md)

## Tech Options (Pick Your Language)

- **Python:** `pytest` eval runner + Langfuse (local Docker or free cloud)
- **TypeScript:** `vitest` eval runner + Langfuse (local Docker or free cloud)

## Build Milestones

- [ ] Create a 25-case golden dataset JSONL file with expected outputs.
- [ ] Run deterministic assertions (schema valid, field accuracy, latency).
- [ ] Add an LLM-as-judge grader on 1-3 rubric for nuanced text fields.
- [ ] Log every eval run as nested spans (extract + repair + judge) in traces.
- [ ] Compare Prompt v1 vs. Prompt v2 (or Model A vs. Model B) side-by-side.
- [ ] Output a summary report: pass rate %, P95 latency, and total token cost.

## Done When

- [ ] A single command (`pytest` / `vitest`) scores any prompt/model change.
- [ ] You can show a real before-vs-after improvement table from trace data.
