<div align="center">

<img src="logo.png" alt="Nyquest" width="140" style="border-radius:24px;margin-bottom:1rem;" />

# nyquest<span>.ai</span>

### Every model. One place. Fewer tokens.

[![Site](https://img.shields.io/badge/nyquest.ai-live-4fd1c5?style=flat-square)](https://nyquest.ai)
[![App](https://img.shields.io/badge/app.nyquest.ai-chat-4fd1c5?style=flat-square)](https://app.nyquest.ai)
[![Docs](https://img.shields.io/badge/docs.nyquest.ai-reference-4fd1c5?style=flat-square)](https://docs.nyquest.ai)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-c084fc?style=flat-square)](https://github.com/Nyquest-ai/nyquest-claude-mcp)

</div>

---

**Nyquest** routes every request to the right model, grounds it with memory and live web data,
and compresses what goes over the wire. The platform runs at [app.nyquest.ai](https://app.nyquest.ai);
the compression engine, the Claude Code plugin and the SDKs live here.

## Claude Code plugin

Keeps large tool results out of Claude's context: parks them on disk, leaves an exact-line
digest, and lets Claude recall precise slices on demand. Measured on a 13-turn session:
**−57% cost, −52% final context, identical output.** Free; no account needed for local mode.

```
/plugin marketplace add Nyquest-ai/nyquest-claude-marketplace
/plugin install nyquest@nyquest
```

## Repositories

| Repository | What it is |
|---|---|
| [nyquest-claude-mcp](https://github.com/Nyquest-ai/nyquest-claude-mcp) | Context Manager plugin for Claude Code (hook + MCP server) |
| [nyquest-claude-marketplace](https://github.com/Nyquest-ai/nyquest-claude-marketplace) | Plugin marketplace: `/plugin marketplace add Nyquest-ai/nyquest-claude-marketplace` |
| [nyquest-rust-fullstack-3.2.0](https://github.com/Nyquest-ai/nyquest-rust-fullstack-3.2.0) | Semantic compression proxy for LLMs, full Rust stack (open source) |

<div align="center">

[nyquest.ai](https://nyquest.ai) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/company/nyquest-ai/)

</div>
