---
name: "Hemmingway Cloud"
link: "https://cloud.hemmingway.io/"
tags: [mcp]
---

OpenAI-compatible LLM inference API serving `qwen4-35b` (1,500 tok/s, 1M context, 65,536 max output; $0.30/1M input, $0.06/1M cached, $1.00/1M output) and `hemmingway-1.5` / `hemmingway-1` (262,144 context, 32,768 max output; $0.72/1M input, $0.072/1M cached, $2.70/1M output).

The vendor also provides a local stdio MCP server ([hemmingway-mcp-server](https://github.com/lukeckprobierts/hemmingway-mcp-server)) whose `fast_complete` tool calls `https://cloud.hemmingway.io/v1` with `HEMMINGWAY_API_KEY`.
