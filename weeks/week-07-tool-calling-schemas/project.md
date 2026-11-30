# Week 07 Project: Natural-Language API and Database Assistant

Build a raw tool-calling assistant (no agent framework) over a real SQLite or
Postgres sample DB with 4 typed read tools and strict error recovery.

## Concepts Applied

- [Function and Tool Calling](concepts/function-tool-calling.md)
- [Tool Design Patterns](concepts/tool-design-patterns.md)
- [Tool Error Recovery](concepts/tool-error-recovery.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** Official LLM SDK + Pydantic/Zod + SQLite/Postgres

## Build Milestones

- [ ] Expose 4 typed read-only tools (no raw SQL strings!) with enum filters.
- [ ] Write the `while` tool loop manually handling parallel tool calls.
- [ ] Validate every tool arg with Pydantic/Zod and cap rows (`limit <= 25`).
- [ ] Return actionable recovery messages on bad args without crashing.
- [ ] Test 15 queries: multi-tool lookups, empty results, and invalid requests.

## Done When

- [ ] Invalid model arguments self-correct on the next turn without 500 errors.
- [ ] Zero raw SQL execution or unbounded payload dumps are possible.
