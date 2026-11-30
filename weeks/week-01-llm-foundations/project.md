# Week 01 Project: CLI Token Inspector and Streaming Chat

Build a small CLI tool that inspects tokenization before calling an LLM API,
streams responses live, and reports exact token usage and cost.

## Concepts Applied

- [Tokenization](concepts/tokenization.md)
- [LLM Inference and Sampling](concepts/llm-inference-sampling.md)
- [LLM APIs and Streaming](concepts/llm-apis-streaming.md)

## Tech Options (Pick Your Language)

- **Python:** `tiktoken` / model token counter + `openai` or `google-genai` SDK
- **TypeScript:** `js-tiktoken` + official LLM SDK + `fetch` SSE

## Build Milestones

- [ ] Write an `inspect` command printing token IDs, chunks, and count for any
  input text or JSON file.
- [ ] Add a `chat` command that streams tokens to stdout in real time via SSE.
- [ ] Support `--temperature` and `--max-tokens` flags and warn on truncation.
- [ ] Persist multi-turn conversation history locally in a JSON file.
- [ ] Add exponential backoff with jitter on `429`/timeout errors.
- [ ] Print input tokens, output tokens, TTFT, and estimated cost after calls.

## Done When

- [ ] You can explain why two similar prompts have different token costs.
- [ ] Your CLI survives a simulated timeout/429 without crashing.
