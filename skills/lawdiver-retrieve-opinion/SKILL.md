---
name: lawdiver-retrieve-opinion
description: Resolve a U.S. case citation or name in LawDiver and load the full opinion text for reading or quoting. Use when the user has a specific case and wants its text or exact quotes. Not for open-ended topic search; use lawdiver-caselaw-research for that.
---

# Retrieve full opinion text

1. Call `retrieve_case` with the citation or case name.
2. If the match is ambiguous, confirm the `caseId` with the user or present the candidates.
3. Call `get_opinion_text` with the `caseId`. Paginate with `nextOffset` while `truncated` is true.
4. Quote only text the tool returned. Prefer it over search excerpts.
5. Optionally call `get_good_law` or `goodlaw_check` for treatment, and `view_case` for a metadata summary.

Never invent pin cites. Never claim a full read if you stopped while the result was still truncated.
