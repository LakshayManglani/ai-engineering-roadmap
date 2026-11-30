# Week 02 Project: Deterministic Structured Data Extractor

Build a service that extracts messy text (invoices, resumes, or bug reports)
into strict typed JSON, repairs invalid outputs, and rejects bad inputs.

## Concepts Applied

- [Prompt Architecture](concepts/prompt-architecture.md)
- [Structured Outputs and Schemas](concepts/structured-outputs.md)
- [Prompt Failure Modes](concepts/prompt-failure-modes.md)

## Tech Options (Pick Your Language)

- **Python:** FastAPI + Pydantic v2 + official LLM SDK
- **TypeScript:** Fastify/Express + Zod or TypeBox + official LLM SDK

## Build Milestones

- [ ] Define a strict typed schema with enums, field descriptions, and nulls.
- [ ] Build an extraction prompt separating rules from delimited raw input.
- [ ] Validate every model response with Pydantic or Zod/TypeBox.
- [ ] Implement a 1-retry repair loop passing validation errors back to LLM.
- [ ] Test against 15 messy inputs (missing fields, weird formatting,
  injection attempt inside text).
- [ ] Log pass rate on first attempt vs. after repair retry.

## Done When

- [ ] Zero unvalidated objects ever leave your extractor function.
- [ ] Missing fields return `null` instead of hallucinated guesses.
