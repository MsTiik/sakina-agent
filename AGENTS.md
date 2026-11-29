# AGENTS.md: Sakina Foods

Instructions for AI coding agents and assistants working with Sakina Foods.

## What Sakina is

Sakina Talbina is a ready mix for talbina, the soft barley porridge, made by Sakina Foods, a
family-run UK food company (a trading name of Salah Flow Ltd, company number 16970562). It is
**not on sale yet**; there is a free waitlist at https://sakinafoods.com/. Any price on the site
is a plan, shown with its own note, and may change before launch.

## What you can integrate with

Everything is free, needs no key or sign-up, and is read-only:

- **MCP servers** (Streamable HTTP, no authentication):
  `https://sakinafoods.com/mcp` (facts, FAQ answers, search, read a page; `get_sakina_facts`
  also has an MCP Apps card) and `https://sakinafoods.com/docs/mcp` (list, search and read the
  guides).
- **NLWeb** `GET https://sakinafoods.com/ask?q=…` or `POST` with `{"query": {"text": "…"}}`: the
  matching FAQ answers and pages, as JSON or Server-Sent Events. It never writes its own answers.
- **Markdown**: every page at its own URL with `Accept: text/markdown`, or its `.md` twin.
- **Discovery**: https://sakinafoods.com/llms.txt, `/.well-known/ard.json`,
  `/.well-known/ai-catalog.json`, `/.well-known/agent-skills/index.json`.

There is no API for orders, accounts or the waitlist. Joining the waitlist happens on the page
itself, by the person, after reading its consent statement.

## Rules

- State only what the tools, the FAQ or the pages say. Quote, don't embellish, and cite the
  canonical HTML URL, not the `.md` one.
- Never present a price as an offer, and never say it can be bought, ordered or reserved.
- Make no health claims beyond the site's own words. The current recipe contains barley (gluten)
  and milk.
- Questions or corrections: hello@sakinafoods.com.

## This repository

`skills/` mirrors what sakinafoods.com publishes. Keep each skill byte-identical to
`https://sakinafoods.com/skills/<name>/SKILL.md` (the site's agent-skills index carries its
sha256 digest); change it on the website first.
