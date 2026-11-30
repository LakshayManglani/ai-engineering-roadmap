# Concept: LLM-as-a-Judge

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Judge patterns (`working`):**
  - [ ] Reference-based (compare candidate vs. expected answer)
  - [ ] Reference-free (score faithfulness, tone, or policy adherence)
  - [ ] Pairwise A/B comparison (which output is better and why)
- [ ] **Rubric design (`implement`):**
  - [ ] Binary pass/fail or tight 1-3 scale beats vague 1-10 scores
  - [ ] Require short `reason` field before `score` in judge JSON schema
- [ ] **Known judge biases (`working`):**
  - [ ] Verbosity bias (preferring longer answers)
  - [ ] Position bias (favoring Option A in A/B comparisons — swap order!)
  - [ ] Calibration against a small human-labeled subset

## Skip For Now

- Training custom reward models (RLHF / DPO)

## Must-Answer Questions

- [ ] Why do binary or 1-3 rubrics outperform 1-10 grading scales?
- [ ] How do you detect and cancel position bias in pairwise A/B evals?
- [ ] Why should a judge output its reasoning before its final score?
- [ ] How do you verify your LLM judge agrees with human judgment?
