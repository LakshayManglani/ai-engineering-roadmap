# Concept: Model Context Protocol (MCP)

- **Target depth:** Working + Implement an MCP server
- **Estimated time:** 2.5 hours
- **AI tutor prompt:** Teach each unchecked item to the stated depth, obey the
  Skip list, and test me with the Must-Answer Questions.

## Recursive Concept Tree

- [ ] **Why MCP exists (`intuition`):**
  - [ ] N×M integration problem -> standardized `Host <-> Client <-> Server`
  - [ ] Write a tool server once, plug into any MCP-compatible host/agent
- [ ] **Core primitives (`working`):**
  - [ ] **Tools:** Model-invoked executable functions with JSON schemas
  - [ ] **Resources:** Read-only URI-addressed data/files exposed to context
  - [ ] **Prompts:** Reusable prompt templates exposed by the server
- [ ] **Transports (`working`):**
  - [ ] `stdio` (local CLI tools) vs. Streamable HTTP (remote hosted servers)
- [ ] **Security (`working`):**
  - [ ] Input validation, auth scopes, and never trusting third-party servers

## Skip For Now

- Custom JSON-RPC framing from scratch (use official TypeScript/Python SDK)

## Must-Answer Questions

- [ ] What is the difference between an MCP Tool, Resource, and Prompt?
- [ ] When do you pick `stdio` vs. Streamable HTTP transport for an MCP server?
- [ ] How does MCP reduce glue code across different AI apps and clients?
- [ ] Why is connecting an unvetted remote MCP server a security risk?
