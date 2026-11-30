# Concept: Production Monitoring and Feedback

- **Target depth:** Working
- **Estimated time:** 1.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Live production signals (`working`):**
  - [ ] Thumbs up/down, copy/regenerate rate, and abstention/refusal rate
  - [ ] Cost per solved task, P95 latency, and fallback error rate
- [ ] **The data flywheel (`implement`):**
  - [ ] Turn flagged bad prod traces directly into new golden eval test cases
- [ ] **Provider drift (`intuition`):**
  - [ ] Why silent upstream model snapshot updates break prompts over time
  - [ ] Pinning dated model snapshots instead of floating `-latest` aliases

## Skip For Now

- Custom Grafana anomaly ML models

## Must-Answer Questions

- [ ] Why is a high "regenerate" or "copy-edit" rate a strong negative signal?
- [ ] How do failed production traces grow your golden eval dataset over time?
- [ ] Why should production apps pin dated model versions over `latest`?
- [ ] What 4 numbers belong on a 1-screen AI ops health dashboard?
