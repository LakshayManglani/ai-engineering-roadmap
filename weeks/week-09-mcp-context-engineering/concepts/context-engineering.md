# Concept: Context Engineering and Compaction

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Context as scarce RAM (`intuition`):**
  - [ ] More tokens != better accuracy; noisy history causes instruction drift
- [ ] **4 core context tactics (`implement`):**
  - [ ] **Write:** Save scratchpads/facts to external state outside prompt
  - [ ] **Select:** Pull only relevant chunks/tools needed for current step
  - [ ] **Compress:** Rolling summary of older turns (`compaction`)
  - [ ] **Isolate:** Run sub-tasks in clean contexts returning only summaries
- [ ] **Tool-output hygiene (`implement`):**
  - [ ] Prune old raw tool JSON blobs after extracting key facts

## Skip For Now

- Custom attention-sink or RoPE scaling papers

## Must-Answer Questions

- [ ] Why does dumping every past tool output into history degrade accuracy?
- [ ] What is context compaction, and when should an agent trigger it?
- [ ] How does sub-task context isolation keep the main agent focused?
- [ ] How do you verify compaction did not drop critical user constraints?
