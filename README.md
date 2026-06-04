# devxcoder-unpacked

![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat&logo=cloudflare&logoColor=white)

An interactive deep-dive into Claude Code's internals — the agent loop, 50+ tools, multi-agent orchestration, hooks system, and underdocumented features most developers never find. Deployed as a single self-contained HTML page on Cloudflare Workers.

---

## What It Covers

- **Agent loop** — how Claude Code processes tool calls, manages context, and decides next steps
- **50+ tools** — full reference with real use cases (Read, Edit, Bash, Agent, Glob, Grep, and more)
- **Multi-agent patterns** — Agent tool, subagent types, parallel spawning, foreground vs background
- **Hooks system** — lifecycle hooks (SessionStart, PreToolUse, PostToolUse, Stop), stdin protocol, exit codes
- **Underdocumented features** — settings.json, permissions model, model overrides, memory protocol, skills

## What I Built

A single self-contained HTML file with no build step or dependencies. The challenge was making dense technical content navigable — the page uses collapsible sections, a sticky nav, and code-highlighted examples to let developers jump directly to what they're looking for. Deployed via Cloudflare Workers wrangler deploy from a local directory (no git integration, direct upload model).

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Format | Single-file HTML (inline CSS + JS) |
| Hosting | Cloudflare Workers |
| Deploy | wrangler deploy (direct upload) |
