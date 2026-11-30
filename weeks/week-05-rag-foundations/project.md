# Week 05 Project: Cited Technical-Docs Q&A Assistant

Build a full RAG pipeline over real technical documentation that splits by
headers, streams answers with verified inline citations, and refuses unknowns.

## Concepts Applied

- [Document Ingestion and Chunking](concepts/document-ingestion-chunking.md)
- [Grounding and Citations](concepts/retrieval-grounding-citations.md)
- [RAG Failure Modes](concepts/rag-failure-modes.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** FastAPI or Fastify + Postgres `pgvector` + SSE UI/CLI

## Build Milestones

- [ ] Build a Markdown header-aware chunker (400-600 tokens, 15% overlap).
- [ ] Prepend doc title + heading path and hash content for clean re-upserts.
- [ ] Format top-5 chunks with `[chunk_id]` tags into a strict grounded prompt.
- [ ] Stream answers via SSE with inline `[1]` citations linked to real chunks.
- [ ] Validate all cited IDs and refuse when retrieval scores fail threshold.
- [ ] Log 10 failure cases split into `retrieval_miss` vs. `generation_miss`.

## Done When

- [ ] Asking an out-of-scope question returns a clean refusal, not guesswork.
- [ ] Every factual claim links to a real chunk you can click or inspect.
