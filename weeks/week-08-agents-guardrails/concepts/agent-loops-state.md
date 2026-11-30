# Concept: Agent Loops and State

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Workflows vs. agents (`working`):**
  - [ ] Workflow: fixed code-defined steps (`A -> B -> C`) using LLM calls
  - [ ] Agent: LLM decides dynamically which tool or next step to take
  - [ ] **How deep:** Know why deterministic workflows beat open-ended agents
    whenever the path is predictable
- [ ] **Core patterns (`working`):**
  - [ ] ReAct loop (Reason -> Act -> Observe -> Repeat)
  - [ ] Plan-and-execute (draft numbered plan -> run steps -> synthesize)
- [ ] **State and memory (`implement`):**
  - [ ] Explicit state object (`step_count`, `collected_facts`, `errors`)
  - [ ] Clean exit states (`completed`, `needs_human`, `budget_exhausted`)

## Skip For Now

- Hierarchical 5-agent swarms debating each other before 1-agent reliability

## Must-Answer Questions

- [ ] When should you build a fixed workflow instead of an autonomous agent?
- [ ] Why does compound accuracy (`0.9^10 = 35%`) hurt long 10-step agents?
- [ ] What belongs in explicit agent state outside raw message history?
- [ ] Why must every agent loop define explicit terminal exit conditions?
