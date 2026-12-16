---
name: lawdiver-caselaw-research
description: Search U.S. federal and state caselaw in LawDiver with a required jurisdiction, then summarize hits with real citations and good-law flags. Use when the user wants case research, case law on an issue, or supporting authorities. Not for non-legal web search, drafting filings, or inventing citations.
---

# Caselaw research (LawDiver)

Use the LawDiver MCP tools only for primary law. Never invent case names, citations, holdings, or good-law status.

## Query shape

- Write short factual statements, not questions ending in `?`.
- Expand acronyms (ADA, FMLA, BIPA).
- Run at most four `search_cases` calls in parallel, and triage before widening.
- On the first pass set `includeCaseCard: true` when supported.
- For statute-driven issues, call `retrieve_statute` first, then search with the section heading terms.

## Steps

1. If the jurisdiction is missing, ask once (state, circuit, SCOTUS, all federal). Do not run an unscoped national search.
2. Call `list_jurisdictions` only when the user needs codes.
3. Call `search_cases` with `query`, the required `jurisdiction`, `searchType: "auto"` (or `boolean` as needed), and `limit` 5-15.
4. Triage on hit fields: name, citation, court, date, snippet, good-law flag. Snippets are not the opinion.
5. For full text, call `retrieve_case` if you only have a citation, then `get_opinion_text`, paginating with `nextOffset` while `truncated`.
6. Optionally call `view_case` with a `caseId` or citation for a metadata and good-law summary. It is metadata only; fetch the text before quoting.
7. Answer from tool results only, and flag negative treatment when reported.

## Agency decisions

When the question is about an immigration agency decision or guidance rather than a court opinion (BIA or Attorney General precedent, USCIS Policy Manual, AAO, OCAHO, BALCA, FAM), call `search_agency_decisions` with `lane: "immigration"` or one `agency`. Use `search_cases` for court opinions. If `search_cases` returns `agencyLanes`, follow the hint.

## Output

Lead with the answer, then list authorities as: case name, citation, court, year, one-line relevance, and good-law status as returned. State the jurisdiction and queries used. An empty list is not proof the authority does not exist.

This is a research aid, not legal advice. Tell the user to read and verify each authority before relying on it.

## See also

- `references/tool-map.md` for the tool map, boolean connectors, and jurisdiction objects.
