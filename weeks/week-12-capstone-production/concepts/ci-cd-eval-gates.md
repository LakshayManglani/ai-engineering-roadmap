# Concept: CI/CD Eval Gates

- **Target depth:** Implement in GitHub Actions / CI
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Two-tier CI evals (`implement`):**
  - [ ] Fast PR checks: mocked LLM responses + schema/guardrail/unit tests
  - [ ] Live smoke evals: 15-30 golden cases run on prompt/model changes
- [ ] **Pass/fail thresholds (`working`):**
  - [ ] Block merge if Recall@5, schema pass rate, or injection refusal drops
  - [ ] Keep CI fast and cheap (use fast tier or small slice on every PR)
- [ ] **Prompt versioning (`implement`):**
  - [ ] Store prompts in versioned files/registry, never scattered strings

## Skip For Now

- Complex multi-armed bandit online traffic-splitting platforms

## Must-Answer Questions

- [ ] Why should PR unit tests mock LLM calls while prompt PRs run live evals?
- [ ] What 3 regression metrics should block a prompt change from merging?
- [ ] Why do versioned prompt files make production rollbacks trivial?
- [ ] How do you keep live CI eval suites cheap and under 60 seconds?
