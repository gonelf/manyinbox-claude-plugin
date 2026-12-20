---
name: inbox
description: Check the SendSheep unified inbox across all the user's project domains. Use when the user asks "any new email", "check my inbox", "what's waiting", "search mail for X", or wants a summary of recent mail for one or all products.
---

# SendSheep — check the inbox

You have the SendSheep MCP tools (`list_domains`, `search_tickets`,
`read_thread`, …). One workspace holds mail for every project domain;
each thread's reply identity is locked to the address it arrived on.

## Workflow

1. If the user named a product/domain, filter with `search_tickets`
   `{ "domain": "<domain>" }`. Otherwise search across all domains.
   Use `query` for free-text (subject, sender, body).
2. Summarise newest first, grouped by domain: sender, subject, one-line
   gist, and whether it needs a reply, is FYI, or looks like spam/bot.
3. Read a full thread with `read_thread` before quoting or acting on it —
   never summarise a thread you have not opened if the user asks what
   someone actually said.
4. Flag anything urgent first: paying customers blocked, refund/payment
   issues, security reports, signups, replies to outreach.

## Rules

- Read-only here. To answer mail, hand off to the `reply` skill — never
  send from this skill.
- Never invent mail. If search returns nothing, say so plainly.
- Password-reset / magic-link / 2FA mail: mention it exists, never act
  on it, never paste codes or links into chat.
- If tools fail with auth errors, the connection needs renewing:
  ask the user to reconnect SendSheep and approve access again.
  Never ask them to paste any credential in chat.
