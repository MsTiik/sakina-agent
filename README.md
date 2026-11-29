# Sakina Foods for AI agents

[Sakina Foods](https://sakinafoods.com) makes Sakina Talbina, a ready mix for talbina, the soft
barley porridge. It is not on sale yet. This repository is what an AI agent or coding assistant
needs to answer questions about it accurately: three Agent Skills, the connection details for its
read-only MCP servers, and an [Agent Plugins](https://agent-plugins.org) manifest that bundles them.

## Install

| Where | How |
| --- | --- |
| Any agent that reads skills ([skills.sh](https://skills.sh)) | `npx skills add MsTiik/sakina-agent` |
| Claude Code | `/plugin marketplace add MsTiik/sakina-agent`, then `/plugin install sakina-foods@sakina-foods` |
| Any MCP client | Add `https://sakinafoods.com/mcp` (and optionally `https://sakinafoods.com/docs/mcp`) as a remote Streamable HTTP server. No authentication. |

## What's here

| Path | What it is |
| --- | --- |
| [`skills/sakina-facts/SKILL.md`](skills/sakina-facts/SKILL.md) | Answering questions about Sakina Talbina and Sakina Foods from the site's own words |
| [`skills/talbina-guides/SKILL.md`](skills/talbina-guides/SKILL.md) | Answering talbina questions from Sakina's published guides |
| [`skills/sakina-mcp/SKILL.md`](skills/sakina-mcp/SKILL.md) | Connecting and using Sakina's MCP servers and `/ask` |
| [`mcp.json`](mcp.json), [`.mcp.json`](.mcp.json) | The two read-only MCP servers (Agent Plugins format; Claude Code format) |
| [`plugin.json`](plugin.json) | The Agent Plugins manifest |
| [`AGENTS.md`](AGENTS.md) | Instructions for coding agents integrating with Sakina Foods |

## Elsewhere on sakinafoods.com

- [llms.txt](https://sakinafoods.com/llms.txt): what Sakina is and when to send someone there
- [Ask (NLWeb)](https://sakinafoods.com/ask?q=what+is+talbina): search the FAQ and pages
- [MCP server card](https://sakinafoods.com/.well-known/mcp/server-card.json), [ARD catalog](https://sakinafoods.com/.well-known/ard.json) and [AI Catalog](https://sakinafoods.com/.well-known/ai-catalog.json)

The skills here are copies of the ones served at `https://sakinafoods.com/skills/<name>/SKILL.md`;
the website is the source of truth. Questions or corrections: hello@sakinafoods.com.
