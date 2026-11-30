# Concept: Bounded Autonomy and Approval Gates

- **Target depth:** Implement in production code
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Hard resource bounds (`implement`):**
  - [ ] `max_steps` cap (e.g., 6-10 steps max)
  - [ ] `max_tokens` / `max_cost_usd` budget per run
  - [ ] Wall-clock timeout per tool and per agent run
- [ ] **Loop detection (`implement`):**
  - [ ] Detecting repeated identical `(tool, args)` calls and breaking early
- [ ] **Human-in-the-loop (HITL) (`implement`):**
  - [ ] Pausing execution before irreversible writes (email, PR, delete, charge)
  - [ ] Presenting structured diff/action plan for user approve/reject/edit

## Skip For Now

- Long-running durable execution clusters (Temporal/Inngest) until needed

## Must-Answer Questions

- [ ] What happens in production when an agent hits an API error without a
  `max_steps` or duplicate-call breaker?
- [ ] Which tool categories require a mandatory human approval gate?
- [ ] How do you gracefully summarize partial progress if `max_steps` hits?
- [ ] Why should cost/token tracking update after *every* turn, not at the end?
