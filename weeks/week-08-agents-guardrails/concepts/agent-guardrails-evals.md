# Concept: Agent Guardrails and Trajectory Evals

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Prompt-injection defense (`working`):**
  - [ ] Treating fetched web/issue/email text as untrusted data, never commands
  - [ ] Scoping tool permissions (least privilege; allowlists on paths/URLs)
- [ ] **Input and output guardrails (`implement`):**
  - [ ] Blocking forbidden actions/domains deterministically in code
  - [ ] Verifying final response matches grounded tool observations
- [ ] **Trajectory evals (`implement`):**
  - [ ] Checking: did the agent call the *right* tools in valid order?
  - [ ] Checking: did it refuse or pause when input contained bad instructions?
  - [ ] Measuring avg steps and tokens per solved task

## Skip For Now

- Fine-tuning dedicated guardrail classifier models from scratch

## Must-Answer Questions

- [ ] Why is least-privilege tool scoping stronger than system-prompt rules?
- [ ] How can an external GitHub issue or webpage hijack an unguarded agent?
- [ ] Why is checking only the final text output insufficient for agent evals?
- [ ] What 3 metrics should every agent trajectory eval report?
