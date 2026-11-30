# Week 09 Project: Custom MCP Server and Context-Managed Client

Build a reusable MCP server exposing local docs/repo tools and connect it to
an agent client that compacts long histories and preserves prompt prefixes.

## Concepts Applied

- [Model Context Protocol (MCP)](concepts/model-context-protocol.md)
- [Context Engineering and Compaction](concepts/context-engineering.md)
- [Prompt Caching](concepts/prompt-caching.md)

## Tech Options (Pick Your Language)

- **TypeScript or Python:** Official MCP SDK (`@modelcontextprotocol/sdk` or
  `mcp` Python package)

## Build Milestones

- [ ] Build an MCP server over `stdio` exposing 2 Tools and 1 Read Resource.
- [ ] Test the MCP server independently with MCP Inspector or unit tests.
- [ ] Connect your agent client to discover and invoke MCP tools dynamically.
- [ ] Add automatic history compaction + old-tool-output pruning past 6 turns.
- [ ] Order prompt blocks static-first so prefix tokens stay stable on turns.

## Done When

- [ ] Your MCP server works in both your client and an external MCP host.
- [ ] Token usage over a 15-turn session stays bounded instead of exploding.
