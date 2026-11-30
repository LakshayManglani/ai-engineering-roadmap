# Concept: Tool Design Patterns

- **Target depth:** Working + Implement
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Granularity (`working`):**
  - [ ] Single-purpose tools (`search_orders(status, limit)`) vs. mega-tools
  - [ ] Keeping active tool count small (models degrade past ~15-20 tools)
- [ ] **Prompt-quality schemas (`implement`):**
  - [ ] Crystal-clear tool descriptions: *when* to call and *when not* to call
  - [ ] Strict enums, defaults, and pagination limits (`max_limit = 50`)
- [ ] **Safety by design (`working`):**
  - [ ] Separating read-only tools from write/destructive tools
  - [ ] Idempotency keys for state-changing actions

## Skip For Now

- Dynamic vector-indexed tool registries over 1,000+ APIs (intro in Week 09)

## Must-Answer Questions

- [ ] Why do 40 tiny overlapping tools hurt model tool-selection accuracy?
- [ ] Why must search/list tools enforce hard pagination or row caps?
- [ ] How do parameter descriptions and enums prevent invalid tool calls?
- [ ] Why should read tools and write/delete tools never share one endpoint?
