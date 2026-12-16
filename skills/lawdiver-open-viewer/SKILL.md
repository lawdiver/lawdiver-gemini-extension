---
name: lawdiver-open-viewer
description: Open a U.S. case or a statute, regulation, rule, or constitutional provision in LawDiver's viewer tools. Use when the user asks to see, open, view, or browse a case or authority. Fetch the text before quoting it in chat.
---

# Open in the LawDiver viewer

Hosts that render MCP Apps show an interactive viewer. Gemini CLI is text-only, so these tools return a structured summary (metadata, good-law status, citing cases) that you should present in the terminal.

## Cases

1. Call `view_case` with a `query` (citation or name) or a `caseId`.
2. The result is metadata only. Call `get_opinion_text` before quoting.
3. For more treatment detail, call `get_good_law` or `goodlaw_check`.

## Statutes, regulations, rules, constitutions

1. Call `view_authority` with a section cite or `authorityKey`.
2. Quote tool text only when present. Never invent provisions that are unavailable.

Do not use `view_case` for statutes or `view_authority` for cases.
