# Week 12 Project: End-to-End Dockerized Production AI Capstone

Combine RAG, bounded tool/agent execution, gateway resilience, eval CI gates,
and security boundaries into one polished, deployed Applied AI product.

## Concepts Applied

- [CI/CD Eval Gates](concepts/ci-cd-eval-gates.md)
- [AI Security and Privacy](concepts/ai-security-privacy.md)
- [Production Monitoring and Feedback](concepts/production-monitoring.md)

## Tech Options (Pick Your Language)

- **Full-Stack AI:** Python/FastAPI or TypeScript backend + React/Nuxt UI +
  Postgres (`pgvector`) + Redis + Langfuse + Docker Compose

## Build Milestones

- [ ] Combine hybrid RAG + bounded tool calling + HITL gate into one workflow.
- [ ] Enforce per-user `tenant_id` DB filtering, rate limits, and input caps.
- [ ] Add Redis caching, provider fallback, and Langfuse span tracing.
- [ ] Wire GitHub Actions CI running mocked unit tests + live eval gate.
- [ ] Add thumbs up/down feedback button saving bad traces to review queue.
- [ ] Ship clean README with architecture diagram, eval table, and 2-min demo.

## Done When

- [ ] `docker compose up` boots the entire system cleanly on a fresh machine.
- [ ] Any engineer can inspect code, run evals, and test the live URL in 2 mins.
