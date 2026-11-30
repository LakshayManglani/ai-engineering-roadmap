# Week 10 Project: Resilient Multi-Provider AI Gateway

Build a thin AI gateway service behind a unified endpoint supporting Redis
exact caching, complexity-based model routing, and automatic provider fallback.

## Concepts Applied

- [Latency and Streaming UX](concepts/latency-streaming-ux.md)
- [Caching and Model Routing](concepts/caching-model-routing.md)
- [Resilient AI Gateways](concepts/resilient-ai-gateways.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** FastAPI or Fastify + Redis + 2 free LLM providers

## Build Milestones

- [ ] Wrap 2 LLM providers behind one unified `generate()` / `stream()` API.
- [ ] Add Redis exact-match caching for `temperature=0` requests with TTL.
- [ ] Implement a simple rule/heuristic router (small model vs. strong model).
- [ ] Add circuit breaker + auto failover when Provider A returns `5xx`/`429`.
- [ ] Run a 50-request benchmark comparing uncached vs. cached P95 & cost.

## Done When

- [ ] Killing Provider A mid-test seamlessly serves requests via Provider B.
- [ ] Cache hit latency drops below `20ms` and saves measurable tokens.
