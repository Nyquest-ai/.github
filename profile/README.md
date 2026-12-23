<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/nyquest-wordmark-dark.svg">
  <img src="brand/nyquest-wordmark-light.svg" alt="Nyquest" width="232" height="56">
</picture>

<br />
<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/eyebrow-dark.svg">
  <img src="brand/eyebrow-light.svg" alt="Multi-model AI platform">
</picture>

# Hundreds of models. One API.

Route prompts, compare answers, and track costs across AI providers.<br />
Build with the API or start in the Nyquest workspace.

[![Site](https://img.shields.io/badge/nyquest.ai-live-2349ce?style=flat-square&labelColor=091935)](https://nyquest.ai)
[![App](https://img.shields.io/badge/app.nyquest.ai-chat-2349ce?style=flat-square&labelColor=091935)](https://app.nyquest.ai)
[![Docs](https://img.shields.io/badge/docs.nyquest.ai-reference-2349ce?style=flat-square&labelColor=091935)](https://docs.nyquest.ai)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-2349ce?style=flat-square&labelColor=091935)](https://github.com/Nyquest-ai/nyquest-claude-mcp)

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
