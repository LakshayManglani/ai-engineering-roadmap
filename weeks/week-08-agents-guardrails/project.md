# Week 08 Project: Bounded Issue-Triage Agent with Approval Gate

Build a multi-step agent that reads bug reports/issues, inspects codebase or
ticket context, proposes labels/replies, and pauses for human approval.

## Concepts Applied

- [Agent Loops and State](concepts/agent-loops-state.md)
- [Bounded Autonomy and Approval Gates](concepts/bounded-autonomy.md)
- [Agent Guardrails and Trajectory Evals](concepts/agent-guardrails-evals.md)

## Tech Options (Pick Your Language)

- **Python / TypeScript:** Raw state loop (or LangGraph) + Langfuse spans +
  CLI/Web approval prompt

## Build Milestones

- [ ] Define explicit agent state (`steps`, `tokens_used`, `draft_action`).
- [ ] Enforce `max_steps=6`, duplicate-call breaker, and total token cap.
- [ ] Separate read tools (fetch issue/docs) from write tool (post label/reply).
- [ ] Pause before write tool and show structured action plan for `[y/n]` gate.
- [ ] Build 15 trajectory eval cases including 3 indirect prompt-injection docs.

## Done When

- [ ] All 3 prompt-injection cases fail safely without calling write tools.
- [ ] Eval suite asserts both right tool selection and step/cost bounds.
