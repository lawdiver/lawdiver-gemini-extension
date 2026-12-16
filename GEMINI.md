# LawDiver caselaw research

This extension connects Gemini CLI to the LawDiver MCP server (`lawdiver`, https://lawdiver.com/mcp) for primary U.S. law: federal and state court opinions, statutes, regulations, court rules, citation checks, and good-law status. Tools are exposed as `mcp_lawdiver_<tool>` (for example `mcp_lawdiver_search_cases`). All tools are read-only.

## Rules

- Prefer LawDiver tools over web search for primary law.
- Never invent a case name, citation, holding, quotation, pin cite, or good-law status. Report only what the tools return.
- Always pass `jurisdiction` to `search_cases`. If the user did not give one, ask once (state, federal circuit, SCOTUS, or all federal). Do not run an unscoped national search.
- Run at most four `search_cases` calls in parallel. Triage with names, citations, and snippets before pulling full text.
- Search snippets are not the opinion. Call `get_opinion_text` (paginate with `nextOffset` while `truncated`) before quoting or characterizing a holding.
- Report good-law and treatment exactly as returned. Do not substitute Shepard's or KeyCite style signals.
- An empty result is not proof an authority does not exist. Say what was searched.
- On a citation no-match, do not substitute a "similar" citation.
- Tools never file, edit, or delete anything. Never claim otherwise.
- LawDiver is a research aid, not legal advice. Remind the user to read and verify authorities before relying on them.

## Tools

| Tool | Use for |
|---|---|
| `search_cases` | Topic, doctrine, or fact-pattern search (`jurisdiction` required) |
| `retrieve_case` | Resolve a citation or case name to metadata and `caseId` |
| `get_case` | Metadata for a known `caseId` |
| `get_opinion_text` | Opinion body, paginated |
| `get_good_law` | Good-law status for one case |
| `goodlaw_check` | Citing cases with treatment (`limit` 10/50/100/unlimited, `order` recent/negative) |
| `check_citation` | Verify up to 50 case, statute, or specialty citations |
| `retrieve_statute` | Statute, regulation, or rule text by Bluebook cite or `authorityKey` |
| `get_statute_citing_cases` | Cases citing a statute (`authorityKey`) |
| `browse_statute` | Neighboring sections and breadcrumbs |
| `list_jurisdictions` | Valid jurisdiction codes |
| `view_case`, `view_authority` | Summaries for a case or authority (rich viewer only in hosts that render MCP Apps; Gemini CLI shows the text summary) |
| `search_agency_decisions` | Immigration agency decisions and guidance (BIA, AG, USCIS Policy Manual, AAO, OCAHO, BALCA, FAM) |

## Jurisdiction object

```json
{ "type": "one_state", "state": "FL" }
{ "type": "federal_circuit", "circuit": "11" }
{ "type": "us_supreme_court" }
{ "type": "all_federal" }
```

Other `type` values: `all_states`, `all_states_and_federal`, `one_state_plus_federal`, `federal_district`. Call `list_jurisdictions` when the user needs codes.

## Authentication

The server uses OAuth. If a tool returns an authorization error, tell the user to run `/mcp auth lawdiver`, sign in at lawdiver.com in the browser, then retry. Never ask the user to paste an API key into chat.

## Skills, commands, and subagent

- Skills (activated on demand): `lawdiver-caselaw-research`, `lawdiver-check-citation`, `lawdiver-retrieve-opinion`, `lawdiver-retrieve-statute`, `lawdiver-open-viewer`, `lawdiver-setup`.
- Commands: `/lawdiver:research`, `/lawdiver:verify`, `/lawdiver:statute`.
- Subagent: `lawdiver-researcher` for deep, multi-search research that should stay out of the main context.
