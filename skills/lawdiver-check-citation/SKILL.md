---
name: lawdiver-check-citation
description: Verify U.S. case, statute, or specialty citations against LawDiver and report match status and good-law treatment. Use when the user asks whether a citation is real, still good law, overruled, or reversed. Never invent treatment signals.
---

# Check citations and good law

Use the LawDiver MCP tools only.

1. Call `check_citation` with `citation` or `citations` (max 50 per call).
2. Report match versus no-match for each citation. Case statuses may be `overruled`, `overruled_in_part`, `reversed`, `reversed_in_part`, `superseded`, `abrogated`, and vacated variants. **Reversed** means reversed on appeal. **Overruled** means a later court rejected the precedent.
3. For more depth, call `retrieve_case`, `get_good_law`, `goodlaw_check`, or `view_case`.
4. For statute or rule hits that carry an `authorityKey`, call `retrieve_statute` or `view_authority`.

Never invent Shepard's or KeyCite style signals. On a no-match, say so and do not substitute a "similar" citation. A no-match means LawDiver did not find it, not that the authority does not exist.
