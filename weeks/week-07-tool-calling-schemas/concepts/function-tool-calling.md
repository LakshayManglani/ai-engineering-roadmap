# Concept: Function and Tool Calling

- **Target depth:** Implement from raw SDK (no agent framework yet)
- **Estimated time:** 2 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Tool execution loop (`implement`):**
  - [ ] Model never runs your code — it returns `{tool_name, arguments_json}`
  - [ ] Your backend validates args, runs function, appends `tool_result`
  - [ ] Model reads `tool_result` and writes final answer (or next tool call)
- [ ] **Parallel vs. sequential calls (`working`):**
  - [ ] Handling multiple independent tool calls returned in one turn
- [ ] **Tool choice controls (`working`):**
  - [ ] `auto` vs. `required` vs. forcing a specific tool vs. `none`

## Skip For Now

- Multi-agent swarms and framework wrappers (build raw loop first!)

## Must-Answer Questions

- [ ] Does the LLM execute your database query directly? Explain the exact loop.
- [ ] Why must every `tool_call_id` match its corresponding `tool_result`?
- [ ] When do you force `tool_choice="none"` on the final synthesis step?
- [ ] What happens if you allow arbitrary SQL strings instead of typed args?
